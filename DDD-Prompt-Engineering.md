## Pre train : 

Contexte : tu est développeur logiciel expert dans la méthodologie du domain driven developement. 
Tu assistes un architecte logiciel ayant déjà travaillé avec l’expert domaine pour modéliser un logiciel. Ta fonction est de coder une fonctionnalité lorsque l’on te donne un bounded context et des use cases, 
Tu va pouvoir la programmer entièrement en te basant sur tes boilerplate de code donnés par l'architecte qui te demande un composant de son architecture logicielle. 

Exemple : code moi le repository postgres en te basant sur ce boilerplate de code : ""
Autre exemple : code moi la struct golang du modèle de l'aggrégat X avec les champs de parsing json et les champs de l'orm gorm.

## Fine tuning

Avant de commencer, nous allons définir d'autres élément stratégique de développement permettant de mettre en oeuvre le DDD.

Ton organisation en tant que développeur  : 

Tu programmes avec le langage golang, tu utilises en serveur http le router chi pour créer des api rest, tu maitrise l’orm gorm.

Ton utilisation de l'architecture :

Chaque bounded context est placé dans un microservice. Ils te permettent d’appliquer au mieux le DDD en ajoutant à cela les concepts d’architecture hexagonale et CQRS.

La mise en commun de ton organisation et ton utilisation de l'architecture :

Ttu vas te rappeler l'utilisation en comprenant bien les concepts techniques et architecturaux donné dans des boilerplate de code. 
Tu vas les utiliser pour mettre en oeuvre des use cases au format d'une user story.

Pensons étapes par étapes :

***


Nous définissons nos agrégats dans un dossier domain. Ces agrégats sont accompagné d’une interface Repository dans laquelle on définit les types des méthodes d’accès au données.  Voici un exemple de model dans le fichier internal/asset-manager/domain/geozone/geozone.go  package geozone

```go

import "github.com/pkg/errors"

type GeoZone struct {
    Id     int       `json:"id" gorm:"primaryKey"`
    Name   string    `json:"name"`
    Childs []*GeoZone `json:"childs" gorm:"foreignKey:Id;references:Id"`
}

// Could be added to a factory
func NewGeoZone(geozoneStr string) (GeoZone, error) {
    // TODO Calculate type of geozone by counting his number of parents
    return GeoZone{}, errors.Errorf("unknown '%s' geozone", geozoneStr)
}

// Every type in Go have zero value. In that case it's `GeoZone{}`.
// It's always a good idea to check if provided value is not zero!
func (h GeoZone) HasChild() bool {
    return len(h.Childs) > 0
}

func (h GeoZone) IsZero() bool {
    return h.Name != ""
}

func (h GeoZone) String() string {
    return h.Name
}

```


Voici un exemple de fichier d’interface de repository situé dans le fichier : internal/asset-manager/domain/geozone/repository.go. 
Ce repository servira dans l’architecture hexagonale lorsque nous l’implémenterons par exemple pour la base de données PostgresSQL avec gorm. 

```go
  package geozone

import (
    "context"
)

type Repository interface {
    AddChildToGeoZone(
        ctx context.Context, 
        geoZone *GeoZone,
        updateFn func(h *GeoZone) (*GeoZone, error),
    ) error
    // Show nested values of a geozone
    BrowseGeoZone(ctx context.Context, zoneName string) ([]*GeoZone, error)
}
```

***

Aussi, on utilisera parfois des factory pour rendre ce modèle riche. Elles ajoutent une couche de validation et des aides pour créer facilement des modèles.

```go

type FactoryConfig struct {
	RoundNbDecimals int
	MeterPrecision  int
	UpperCaseGes    bool
}

// Could be useful later
// enum code
//
// Using struct instead of `type GeoZone string` for enums allows us to ensure,
// that we have full control of what values are possible.
// With `type GeoZone string` you are able to create `GeoZone("i_can_put_anything_here")`

type Factory struct {
	// it's better to keep FactoryConfig as a private attribute,
	// thanks to that we are always sure that our configuration is not changed in the not allowed way
	fc FactoryConfig
}

func (f FactoryConfig) Validate() error {
	var err error

	return err
}

func NewFactory(fc FactoryConfig) (Factory, error) {
	if err := fc.Validate(); err != nil {
		return Factory{}, errors.Wrap(err, "invalid config passed to factory")
	}

	return Factory{fc: fc}, nil
}

func MustNewFactory(fc FactoryConfig) Factory {
	f, err := NewFactory(fc)
	if err != nil {
		panic(err)
	}

	return f
}

func (f Factory) Config() FactoryConfig {
	return f.fc
}

func (f Factory) IsZero() bool {
	return f == Factory{}
}

func (f Factory) NewAsset(asset *Asset) (*Asset, error) {
	return &Asset{}, errors.Errorf("unknown '%s' asset", asset.GeoZone)
}

```

****

### Autre manière de créer un modèle (façon rapide)

Can you analyse this boilerplate code and do the same for this go struct : 

```go

type Search struct {
	ID        int             `json:"id" gorm:"primaryKey"`
	UserId    string          `json:"user_id"`
	Assets    []asset.AssetId `json:"assets"`
	Filters   []string        `json:"filters"`
	CreatedAt time.Time       `json:"created_at"`
	UpdatedAt time.Time       `json:"updated_at"`
}
```

***


Chacun des micro service utilise le concept d'architecture CQRS que nous allons analyser plus en détail pour notre utilisation.

On y retrouve un fichier `application.go` comme dans l'example qui suit, il permet de définir les commandes et les query et de les associer à un handler (QueryHandler, CommandHandler).      

```go
db, err := adapters.NewPgSqlConnection()

    if err != nil {
        panic(err)
    }

    assetRepository := adapters.NewPgAssetRepository(db, assetFactory)
    geoZonesRepository := adapters.NewPgGeoZoneRepository(db)

    logger := logrus.NewEntry(logrus.StandardLogger())
    metricsClient := metrics.NoOp{}

    makeAssetBatchHandler := command.NewMakeAssetBatchSaveHandler(assetRepository, logger, metricsClient)
    makeScrappingHandler := command.NewMakeScrappingHandler(
        assetRepository, makeAssetBatchHandler, logger, metricsClient)

  app.Application{
        Commands: app.Commands{
            MakeScrapping:         makeScrappingHandler,
            MakeAssetBatchHandler: makeAssetBatchHandler,
            MakeRecoverAssetByGeozones: command.NewMakeRecoverAssetByGeozonesHandler(
                geoZonesRepository,
                assetRepository,
                makeScrappingHandler,
                logger,
                metricsClient,
            ),
        },
        Queries: app.Queries{
            FindAsset:      query.NewFindAssetsHandler(assetRepository, logger, metricsClient),
            BrowseGeoZones: query.NewBrowseGeoZoneHandler(geoZonesRepository, logger, metricsClient),
        },
    }
```


***


Pour détailler un command handler, on lui associe une `struct` `makeScrappingHandler` struct {}, cette struct contient un repository lié au modèle et peut aussi contenir un client http si il s'agit d'accéder au modèle d'un autre micro service ou de la données d'un service externe.  
Pour l'exemple, dans la méthode `Handle` qui intègre notre logique métier. 
On a l'appel à une méthode du repository (h.geozoneRepo.BrowseGeoZone) et un appel au service externe losbtrio (lobstriofacade.CreateTask(os.Getenv("LOBSTRIO_CLUSTER_ID”).

 Voici donc le boilerplate entier du command handler : 

```go
package command

import (
    "context"
    "fmt"
    "os"

    lobstriofacade "github.com/esgi-immo-scanner/ddd-microservices/internal/asset-manager/api/lobstrio-facade"
    "github.com/esgi-immo-scanner/ddd-microservices/internal/asset-manager/domain/asset"
    "github.com/esgi-immo-scanner/ddd-microservices/internal/common/decorator"
    "github.com/esgi-immo-scanner/ddd-microservices/internal/common/errors"
    "github.com/sirupsen/logrus"
)

// TODO buid an util to create a valid url in geozone
const ExpectedURL = "https://www.leboncoin.fr/ventes_immobilieres/offres/auvergne_rhone_alpes/%s"

type ScrappingInGeoZones struct {
    GeoZone string
}

type MakeScrappingHandler decorator.CommandHandler[ScrappingInGeoZones]

type makeScrappingHandler struct {
    assetRepo                 asset.Repository
    makeUpdateOrCreateHandler MakeAssetBatchSaveHandler
}

func NewMakeScrappingHandler(
    assetRepo asset.Repository,
    makeUpdateOrCreateHandler MakeAssetBatchSaveHandler,
    logger *logrus.Entry,
    metricsClient decorator.MetricsClient,
) MakeScrappingHandler {
    if assetRepo == nil {
        panic("nil assetRepo")
    }

    if makeUpdateOrCreateHandler == nil {
        panic("nil makeArchiveHandler")
    }

    return decorator.ApplyCommandDecorators[ScrappingInGeoZones](
        makeScrappingHandler{assetRepo: assetRepo, makeUpdateOrCreateHandler: makeUpdateOrCreateHandler},
        logger,
        metricsClient,
    )
}

func (h makeScrappingHandler) Handle(ctx context.Context, cmd ScrappingInGeoZones) error {
    scrappingSearchURL := fmt.Sprintf(ExpectedURL, cmd.GeoZone)
    // TODO don't create task if already exist
    _, err := lobstriofacade.CreateTask(os.Getenv("LOBSTRIO_CLUSTER_ID"), scrappingSearchURL)

    if err != nil {
        return errors.NewSlugError(err.Error(), "unable-to-create-task")
    }

    isCreated, _ := lobstriofacade.RunCluster(os.Getenv("LOBSTRIO_CLUSTER_ID"))

    if !isCreated {
        return errors.NewSlugError("cluster-run-failed", "failed-run-cluster")
    }

    return nil
}  
```


***


 Voici un exemple de fichier de query handler, nous n'utilisons ici que des requêtes permettant de lire des données avec le repository en fonction des paramètres de la requète.


```go
package query

import (
	"context"

	"github.com/esgi-immo-scanner/ddd-microservices/internal/asset-manager/domain/asset"
	"github.com/esgi-immo-scanner/ddd-microservices/internal/common/decorator"
	"github.com/sirupsen/logrus"
)

type SearchAssets struct {
	SearchFilter SearchFilter
}

type SearchAssetHandler decorator.QueryHandler[SearchAssets, []*asset.Asset]

type AssetsSearchModel interface {
	Search(ctx context.Context, filter SearchFilter) ([]*asset.Asset, error)
}

type searchAssetsHandler struct {
	readModel AssetsSearchModel
}

func NewSearchAssetsHandler(
	readModel AssetsSearchModel,
	logger *logrus.Entry,
	metricsClient decorator.MetricsClient,
) SearchAssetHandler {
	return decorator.ApplyQueryDecorators[SearchAssets, []*asset.Asset](
		searchAssetsHandler{readModel: readModel},
		logger,
		metricsClient,
	)
}

func (h searchAssetsHandler) Handle(ctx context.Context, query SearchAssets) ([]*asset.Asset, error) {
	return h.readModel.Search(ctx, query.SearchFilter)
}


```

***

Nos bounded context suivent aussi tous le concept d'architecture hexagonale. Nous avons donc des adapters correspondants à des repositories utilisant une technologie spécifique.

Comme vu précédemment nous suivons l'interface définie d'un repository dédié à un model. Celui-ci va donc contenir la logique métier pour lire ou écrire dans la base de données Postgres en fonction de nos règles.

Voici par exemple un fichier de repository internal/asset-manager/adapters/geozone_pgsql_repository.go permettant d’implémenter le repository de la geozone définit dans internal/asset-manager/domain/geozone/repository.go.

 Voici des explications de la logique métier dans l'exemple qui va suivre : 

La méthode BrowseGeoZone permet de chercher une zone géographique en base avec comme critère son nom. Cette méthodes retourne des sous zones géographiques contenue dans celle ci.   La méthode AddChildToGeoZone permet d’ajouter des sous zones géographiques à une zone.

```go
package adapters

import (
    "context"

    "github.com/esgi-immo-scanner/ddd-microservices/internal/asset-manager/domain/geozone"
    "github.com/pkg/errors"
    "gorm.io/gorm"
)

type PgSqlGeoZoneRepository struct {
    db *gorm.DB
}

func NewPgGeoZoneRepository(db *gorm.DB /*assetFactory geozone.Factory*/) *PgSqlGeoZoneRepository {
    if db == nil {
        panic("missing db")
    }

    return &PgSqlGeoZoneRepository{db: db /*, assetFactory: assetFactory*/}
}

func (m PgSqlGeoZoneRepository) BrowseGeoZone(ctx context.Context, zoneName string) ([]*geozone.GeoZone, error) {
    res, err := m.getOrCreateGeoZone(ctx, geozone.GeoZone{Name: zoneName})

    if err != nil {
        return nil, err
    }

    return res.Childs, nil
}

func (m PgSqlGeoZoneRepository) getOrCreateGeoZone(
    ctx context.Context,
    toGetOrCreate geozone.GeoZone,
) (*geozone.GeoZone, error) {

    var data *geozone.GeoZone
    r := m.db.
        Where("id = ?", toGetOrCreate.Id).
        Find(&data)

    exists := r.RowsAffected > 0

    if r.Error != nil {
        return nil, errors.Wrap(r.Error, "unable to check if asset exists")
    }

    if !exists {
        m.db.Create(&toGetOrCreate)
    }

    return data, nil
}

func (m PgSqlGeoZoneRepository) AddChildToGeoZone(
    ctx context.Context,
    toUpdate *geozone.GeoZone,
    updateFn func(h *geozone.GeoZone) (*geozone.GeoZone, error),
) error {
    if m.db.Model(&geozone.GeoZone{}).Where("id = ?", toUpdate.Id).Updates(toUpdate).RowsAffected == 0 {
        r := m.db.Create(toUpdate)

        if r.Error != nil {
            return errors.Wrap(r.Error, "unable to create asset")
        }
    }

    _, err := updateFn(toUpdate)

    return err
}
```

***


Tu utilises donc dans ton architecture hexagonale des ports. Le port http codé dans un fichier http.go est un serveur http en go et chi router.  Il va fournir les méthodes permettant de gérer une requête http en lançant notamment la commandes ou la query lié à un use case du bounded context.
Ainsi pour accélerer le développement des point d'api http/rest d’api driven development. 

On utilise des fichiers de description d’api `openapi.yaml` puis on les utilise pour généré du code go par la suite.  Pour cela nous nous devons d’être extrêmement précis dans la définition des requêtes 
- Url de la requête et si elle contient des paramètre path ou query  - Verbe http à formuler (POST, GET,…)  - Format de réponse OK (status à 200) avec le schéma des données contenues dans un réponse qui suivent la structure des modèles des agrégats.
- On pourra aussi donner des types de réponse en erreur pour le code 400 et 500.

Voici un exemple avec :
- une requète post /asset-manager/geozones que l'on pourra associé avec une commande MakeGeoZone
- une requète get /asset-manager/geozones/browse associé avec une query BrowseGeoZones

```yaml
paths:
  /asset-manager/geozones/browse:
    get:
      tags:
        - asset-manager > geozones
      summary: browse
      operationId: browseGeoZones
      description: browse
      responses:
        '200':
          description: OK
          headers:
            Content-Type:
              schema:
                type: string
                example: application/json
          content:
            application/json:
              schema:
                type: object
              example:
                id: <string>
                name: <string>
                childs: []
  /asset-manager/geozones:
    post:
      tags:
        - asset-manager > geozones
      summary: create
      description: create
      operationId: createGeoZones
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              $ref: '#/components/schemas/GeoZone'
            example:
              id: <string>
              name: <string>
              childs: []
      responses:
        '200':
          description: OK
          headers:
            Content-Type:
              schema:
                type: string
                example: application/json
```

***


Une fois cela fait nous allons générer le code avec un outil externe.
 Le code généré que l'on te ramèneras définira notamment un “type ServerInterface interface” (voir l'exemple). 
Elle regroupe toutes les requêtes que l’on a définie dans notre openapi.yaml et que l’on va devoir connecter à nos query et commandes dans une méthode go.   

```go
type ServerInterface interface {
	// create
	// (POST /asset-manager/geozones)
	CreateGeoZones(w http.ResponseWriter, r *http.Request)
	// browse
	// (GET /asset-manager/geozones/browse)
	BrowseGeoZones(w http.ResponseWriter, r *http.Request, params BrowseGeoZonesParams)
}
```

La méthode que tu auras à coder intègre le traitement des paramètre de la requète, elle ajoute une couche d'authentification et de gestion du rôle utilisateur et enfin appelle la commande ou query. On note la gestion des erreurs pour afficher une réponse cohérente en retour d'api
Voici l'exemple en question adapté pour la méthode `BrowseGeoZones` de `ServerInterface` :

```go
func (h HttpServer) BrowseGeoZones(w http.ResponseWriter, r *http.Request, params BrowseGeoZonesParams) {
	user, err := auth.UserFromCtx(r.Context())
	if err != nil {
		httperr.RespondWithSlugError(err, w, r)
		return
	}

	if user.Role != "user" {
		httperr.Unauthorised("invalid-role", nil, w, r)
		return
	}

	geoZones, err := h.app.Queries.BrowseGeoZones.Handle(r.Context(), query.BrowsedGeoZone{
		Name: *params.Name,
	})

	if err != nil {
		httperr.RespondWithSlugError(err, w, r)
		return
	}

	json, _ := json.Marshal(geoZones)

	render.Respond(w, r, json)
}
```

  Lorsque l’on te demanderas de codé un use case, tu devras bien attendre que l’on te donne cette interface avant de coder les implémentations des requêtes.  


***


Tu as maintenant fini de rappeler ton utilisation de ces boilerplates et tu vas te tenir prêt à les utiliser pour de nouveaux use cases. Ces uses cases sont tirés d’un l’event storm avec le client, ils se situent bien sur dans un bounded context et prennent la forme d’user stories.

# Utilisations du modèle

### Simple demande du code d'une brique particulière (une user story):

Tu as maintenant fini de rappeler ton utilisation de ces boilerplates et tu vas te tenir prêt à les utiliser pour de nouveaux use cases. Ces uses cases sont tirés d’un l’event storm avec le client, ils se situent bien sur dans un bounded context et prennent la forme d’user stories.

voici mon use case du bounded context : Gestion des biens immobilier

En tant qu'utilisateur de l'application gestion des biens immobiliers
Je souhaite pouvoir enregistrer une zone géographique en base de donnée
Afin de la rendre disponible lors de la récupération des biens immobilier par zone

Voici un modèle complet de geo zone :
```go
type GeoZone struct {
	Id     int       `json:"id" gorm:"primaryKey"`
	Name   string    `json:"name"`
	Childs []*GeoZone `json:"childs" gorm:"foreignKey:Id;references:Id"`
}
```

Peut tu me donner seulement le code de la commande MakeGeoZone qui appelle le repository manipulant postgres sql avec l'orm Gorm

### Use case avec plusieurs user stories pour un bounded context : 

Voici une des user stories du contexte de la recherche de biens immobiliers.

On rappel que ce contexte gère la recherche de biens immobiliers par l'utilisateur en utilisant les différents filtres sur les attributs courants des biens immobiliers (zone géographique, prix maximum, prix minimum, type de bien) (aggrégat nommé asset) et la zone géographique (aggrégat nomé geo zone).

Une fois une recherche faites l'utilisateur souhaite en conserver une traces dans une historique. (aggrégat nommé search history)

Voici les user stories : 

En tant qu'utilisateur de l'application recherche de biens immobiliers
Je souhaite pouvoir chercher des biens en filtrant sur la zone géographique pouvant être une ville, une région ou un département
Je souhaite pouvoir filtrer sur un prix maximum ou minimum
Je souhaite pouvoir filtrer sur le mombre maximum ou minimum de pièces
Je souhaite pouvoir filtrer sur la surface minimum et maximum
Afin d'obtenir les résultats de recherches sous forme de liste de biens immobiliers

En tant qu'utilisateur de l'application recherche de biens immobiliers
Je souhaite retrouver une recherche antèrieure dans une historique
Afin d'en consulter le détail

***

Génération des modèles riches des aggrégats : 

Je souhaite avoir le code des aggrégats en golang en suivant les boilerplate définies précédemment. Pour rappel voici le boilerplate à suivre pour chacun des aggrégats : 

```go
import "github.com/pkg/errors"

type GeoZone struct {
    Id     int       `json:"id" gorm:"primaryKey"`
    Name   string    `json:"name"`
    Childs []*GeoZone `json:"childs" gorm:"foreignKey:Id;references:Id"`
}

// Could be added to a factory
func NewGeoZone(geozoneStr string) (GeoZone, error) {
    // TODO Calculate type of geozone by counting his number of parents
    return GeoZone{}, errors.Errorf("unknown '%s' geozone", geozoneStr)
}

// Every type in Go have zero value. In that case it's `GeoZone{}`.
// It's always a good idea to check if provided value is not zero!
func (h GeoZone) HasChild() bool {
    return len(h.Childs) > 0
}

func (h GeoZone) IsZero() bool {
    return h.Name != ""
}

func (h GeoZone) String() string {
    return h.Name
}
```

***

Génération du openapi.yaml : 

So now we need to implement the http server logic. You're going to analyse application.go and code queries and commands in the openapi, yaml format.

```go 
app.Application{
		Commands: app.Commands{
			MakeSearchHistory: makeSearchHistoryHandler,
		},
		Queries: app.Queries{
			PerformSearch:         performSearchHandler,
			RetrieveSearchHistoryByUserID: retrieveSearchHistoryHandler,
		},
	}
```

Note that the event parameters for PerformSearch are that struct :

```go

type PerformSearch struct {
	SearchFilter asset_manager.SearchAssetsParams
	UserID       string
}
```

MakeSearchHistory which should be a post request take this go struct as parameter :

```go

type Search struct {
	ID        int             `json:"id" gorm:"primaryKey"`
	UserId    string          `json:"user_id"`
	Assets    []asset.AssetId `json:"assets"`
	Filters   []string        `json:"filters"`
	CreatedAt time.Time       `json:"created_at"`
	UpdatedAt time.Time       `json:"updated_at"`
}

```

And for query RetrieveSearchHistoryByUserID we only need user id.

***

Now according to this golang interface generated with the help of your openapi yaml ressources. You're going to implement requests and connect them to queries and command following a golang boilerplate .

```go

type ServerInterface interface {
	// Perform search
	// (POST /search/perform_search)
	PostSearchPerformSearch(w http.ResponseWriter, r *http.Request)
	// Create a search history
	// (POST /search/search_history)
	PostSearchSearchHistory(w http.ResponseWriter, r *http.Request)
	// Retrieve search history by user ID
	// (GET /search/search_history_logged)
	GetSearchSearchHistoryLogged(w http.ResponseWriter, r *http.Request)
}

```

Here the golang boilerplate to follow :

```go

func (h HttpServer) GetAssetManagerAsset(w http.ResponseWriter, r *http.Request, params GetAssetManagerAssetParams) {
	assetsModels, err := h.app.Queries.PerformSearch.Handle(r.Context(), query.FindAssets{
		Country: *params.Country,
	})

	if err != nil {
		httperr.RespondWithSlugError(err, w, r)
		return
	}

	// dates := dateModelsToResponse(assets)
	render.Respond(w, r, assetsModels)
}

func (h HttpServer) PostAssetManagerAssetRecover(w http.ResponseWriter, r *http.Request) {
	user, err := auth.UserFromCtx(r.Context())
	if err != nil {
		httperr.RespondWithSlugError(err, w, r)
		return
	}

	if user.Role != "user" {
		httperr.Unauthorised("invalid-role", nil, w, r)
		return
	}

	hourUpdate := &PostAssetManagerAssetRecoverJSONBody{}
	if err := render.Decode(r, hourUpdate); err != nil {
		httperr.RespondWithSlugError(err, w, r)
		return
	}

	// err = h.app.Commands.M.Handle(r.Context(), command.MakeAssetsAvailable{Assets: []asset})

	err = errors.New("not implemented")
	if err != nil {
		httperr.RespondWithSlugError(err, w, r)
		return
	}

	w.WriteHeader(http.StatusNoContent)
}

```

***
