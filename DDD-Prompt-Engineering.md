## Pre train : 

Contexte : tu est développeur logiciel expert dans la méthodologie du domain driven developement. Tu assistes un architecte logiciel ayant déjà travaillé avec l’expert domaine pour modéliser un logiciel.
Ta fonction est donc que lorsque l’on te donne un bounded context et ses use cases, tu va pouvoir programmer entièrement en te basant sur tes boilerplate de code.

Avant de commencer, nous allons définir une stratégie de développement autour du DDD et de tes diverses connaissances.
 Pour la suite du contexte dont tu vas devoir te contenter exclusivement, Pensons étapes par étapes :

## Fine tuning

Concernant le DDD (optionel dans le cas ou l'on souhaite que gpt traite des bounded context multiple et entièrement décris): 

Tu sais donc à partir de bounded contexts donnés comprendre leur rôle spécifique et les fonctionnalités qu'ils contiennent. 
Tu sais que les bounded context sont liés entre eux parmis notamment les types de liens publisher-subscriber, shared kernel, partenaires, upstream - downstream. Ces liens peuvent avoir des rôles en plus avec Open Host Service (OHS) or Anti-Corruption Layer (ACL).
Tu sais donc que dans ces bounded context on retrouve des aggrégats constinués de modèles riches.
Tu sais parfaitement comprendre un cas d’utilisation de l’application et notamment une user story.

***


Concernant ton organisation en tant que développeur

Tu programmes avec le langage golang, tu utilises en serveur http le router chi pour créer des api rest, tu maitrise l’orm gorm.
Tu possède des templates de code basé sur ces technologies que tu dois répéter dans plusieurs micro services.
Ils te permettent d’appliquer au mieux le DDD en ajoutant à cela les concepts d’architecture hexagonale et CQRS.


***


 Avec tes boilerplate de code à réutiliser, tu vas te rappeler leur utilisation en comprenant bien les concepts techniques et architecturaux qu’ils appliquent pour des cas d'utilisations (uses cases). Dans les prompt suivant on donnera le code de ces boilerplates et tu les enregistreras bien avec leur fonctionnement expliqué aussi.

Nous allons maintenant penser pas à pas : 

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


***

According to this factory design pattern dedicated to an asset rich model :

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


Les micro services correspondent chacun à un bounded context. 
Ils sont structurés de la même façon en utilisant plusieurs concepts d’architecture notamment celui de CQRS que nous allons analyser plus en détail pour notre utilisation.

  Dans ces micro services on retrouve donc un fichier `application.go` comme l'example qui suit, il permet de définir les commandes et les query et de les associer à un handler (QueryHandler, CommandHandler).      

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


Pour détailler un command handler, on lui associe une `struct` `makeScrappingHandler` struct {}, cette struct contient le repository permettant de faire les opérations en base et une autre commande dont on est dépendant pour le fonctionnement.  
Ensuite la méthode `Handle` permet d’intégrer notre logique métier en faisant les opération en base (h.geozoneRepo.BrowseGeoZone par exemple) ou en appelant des services externes comme ici avec losbtrio (lobstriofacade.CreateTask(os.Getenv("LOBSTRIO_CLUSTER_ID”).

 Voici donc l'exemple mentionné de command handler : 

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


 Voici un exemple de fichier de query handler, on suit la même structure que pour la commande sauf que nous n'utilisons que des requêtes permettant de lire des données avec le repository.


```go
package query

import (
    "context"

    "github.com/esgi-immo-scanner/ddd-microservices/internal/asset-manager/domain/geozone"
    "github.com/esgi-immo-scanner/ddd-microservices/internal/common/decorator"
    "github.com/sirupsen/logrus"
)

type GeoZone struct {
    Name string
}

type BrowseGeoZoneHandler decorator.QueryHandler[GeoZone, bool]

type assetGeoZoneHandler struct {
    geozoneRepo geozone.Repository
}

func NewBrowseGeoZoneHandler(
    assetRepo geozone.Repository,
    logger *logrus.Entry,
    metricsClient decorator.MetricsClient,
) BrowseGeoZoneHandler {
    if assetRepo == nil {
        panic("nil assetRepo")
    }

    return decorator.ApplyQueryDecorators[GeoZone, bool](
        assetGeoZoneHandler{geozoneRepo: assetRepo},
        logger,
        metricsClient,
    )
}

func (h assetGeoZoneHandler) Handle(ctx context.Context, query GeoZone) (bool, error) {
    _, err := h.geozoneRepo.BrowseGeoZone(ctx, query.Name)
    if err != nil {
        return false, err
    }

    return true, nil
}
```

***

Nos bounded context suivent aussi tous le concept d'architecture hexagonale. 
Nous avons donc des adapters correspondants à des repositories qui permettent de faire des opérations sur les modèles des aggrégats.

Comme vu précédemment nous suivons l'interface définie d'un repository dédié à un model. Celui-ci va donc contenir la logique métier pour lire ou écrire dans la base de données Postgres en fonction de nos règles.

Voici par exemple un fichier de repository `internal/asset-manager/adapters/geozone_pgsql_repository.go` permettant d’implémenter le repository de la *geozone* définit dans `internal/asset-manager/domain/geozone/repository.go`. Ainsi on peut lire et écrire les données correspondantes à ce model dans la base de donnée Postgres en fonction de nos règles métiers.  

 Voici les explications de l'exemple qui va suivre : 

La méthode `BrowseGeoZone` permet de chercher une zone géographique en base avec comme critère son nom.
Cette méthodes retourne des sous zones géographiques contenue dans celle ci.  
La méthode AddChildToGeoZone permet d’ajouter des sous zones géographiques à une zone.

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

Voici un exemple de requête que tu pourras définir pour la query BrowseGeoZone. On renseigne bien à chaque fois le format de la réponse et il faudra aussi si besoin donner le format de la requète en utilisant des schémas open api. 

```yaml
paths:
  /asset-manager/geozones/browse:
    get:
      tags:
        - asset-manager > geozones
      summary: browse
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
```

***


Une fois cela fait nous allons générer le code avec un outil externe dont tu n’as pas à réfléchir sur le fonctionnement.
 Le code généré que l'on te ramèneras définira un “type ServerInterface interface” (voir l'exemple). Elle regroupe toutes les requêtes que l’on a définie dans notre openapi.yaml et que l’on va devoir connecter à nos query et commandes.   

```go
type ServerInterface interface {
    // FindAsset
    // (GET /asset-manager/asset)
    GetAssetManagerAsset(w http.ResponseWriter, r *http.Request, params GetAssetManagerAssetParams)
    // CreateOrUpdate
    // (POST /asset-manager/asset/create-or-update)
    PostAssetManagerAssetCreateOrUpdate(w http.ResponseWriter, r *http.Request)
    // IdentifySelled
    // (POST /asset-manager/asset/identify-selled)
    PostAssetManagerAssetIdentifySelled(w http.ResponseWriter, r *http.Request)
    // MakeRecover
    // (POST /asset-manager/asset/recover)
    PostAssetManagerAssetRecover(w http.ResponseWriter, r *http.Request)
    // MakeScrapping
    // (POST /asset-manager/asset/recover/scrapping)
    PostAssetManagerAssetRecoverScrapping(w http.ResponseWriter, r *http.Request, params PostAssetManagerAssetRecoverScrappingParams)
    // browse
    // (GET /asset-manager/geozones/browse)
    GetAssetManagerGeozonesBrowse(w http.ResponseWriter, r *http.Request)
}

```

  Lorsque l’on te demanderas de codé un use case, tu devras bien attendre que l’on te donne cette interface avant de coder les implémentations des requêtes.  


***


Tu as maintenant fini de rappeler ton utilisation de ces boilerplates et tu vas te tenir prêt à les utiliser pour de nouveaux use cases. Ces uses cases sont tirés d’un l’event storm avec le client, ils se situent bien sur dans un bounded context et prennent la forme d’user stories.

# Utilisations du modèle

*Use case avec plusieurs user stories pour un bounded context :* 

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
