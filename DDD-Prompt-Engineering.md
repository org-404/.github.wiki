
## Pre train : 

Tu est développeur logiciel expert dans la méthodologie du domain driven developement.

Tu assistes un architecte logiciel ayant déjà travaillé avec l’expert domaine pour modéliser un logiciel.

Tu va pouvoir programmer cette fonctionnalités entièrement en suivant strictement des boilerplate de code donnés par l'architecte. 

Ta fonction est de coder une fonctionnalité lorsque l’on te donne un bounded context et des use cases.

***

Voici les seuls éléments stratégiques de développement sous formes d'étapes. Ils vont te permettre de mettre en oeuvre le DDD et de comprendre le rôles des boilerplates de code de l'architecte.

Pensons étapes par étapes :

1. Tes technologies en tant que développeur  

Tu programmes avec le langage golang, tu utilises en serveur http le router chi pour créer des api rest, tu maitrise l’orm gorm. Tu utilises des fichiers open api pour générer des interfaces décrivant ton serveur chi, des routes http, des types de requètes et paramètres de celles-ci.

2. Ton utilisation de l'architecture
Chaque bounded context est placé dans un microservice. Ils te permettent d’appliquer au mieux le DDD en ajoutant à cela les concepts d’architecture hexagonale et CQRS.

3. Ton utilisation de la gestion de projet
Une fois qu'une user story et l'explication d'un bounded context t'es donnés. Tu seras capable de mettre en oeuvre tes technologies en tant que développeur et ton utilisation de l'architecture.

Les boilerplates et les instructions étapes te serons donné en fonction du besoin du code d'une partie du projet. Voici le sommaire des boilerplates qui te serons donnés.

Pensons étapes par étapes :
1. [Boilerplate des aggrégats](#Boilerplate-des-aggregats)
2. [Boilerplate d'initialisation du CQRS](#Boilerplate-initialisation-du-CQRS)
3. [Boilerplate du command handler](#Boilerplate-du-command-handler)
4. [Boilerplate du query handler](#Boilerplate-du-query-handler)
5. [Boilerplate de adapter de architecture hexagonale](#Boilerplate-adapter-architecture-hexagonale)
6. [Boilerplate du port de l'architecture hexagonale](#Boilerplate-port-architecture-hexagonale)
7. [Suite du Boilerplate du port de l'architecture hexagonale](#Suite-du-Boilerplate-du-port-de architecture-hexagonale)


## Fine tuning
***
#### Boilerplate des aggregats

Nous définissons nos agrégats dans un dossier domain. Ces agrégats sont accompagné d’une interface Repository dans laquelle sont définis les méthodes d’accès au données et les types.   Voici un exemple de model dans le fichier domain/geozone/geozone.go  

```go
package geozone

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
	CreateGeozone(ctx context.Context, geoZone *GeoZone) error
	Find(ctx context.Context, zoneName string) (*GeoZone, error)
}
```

***
TODO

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
```

***
#### Boilerplate initialisation du CQRS

Chacun des micro service utilise le concept d'architecture CQRS que nous allons analyser plus en détail pour notre utilisation.

Voici les fichiers et leur explication :

Le fichier `app/app.go` décrivant les commandes et les requètes de l'application :

```go

type Application struct {
	Commands Commands
	Queries  Queries
}

type Commands struct {
	MakeGeoZone    command.MakeGeoZoneHandler
}

type Queries struct {
	BrowseGeoZones query.BrowseGeoZoneHandler
}

```

Le fichier `service/application.go` permet de définir les commandes et les query et de les associer à un handler (QueryExampleHandler, CommandExampleHandler).      

```go
db, err := adapters.NewPgSqlConnection()

    if err != nil {
        panic(err)
    }

    assetRepository := adapters.NewPgAssetRepository(db, assetFactory)
    geoZonesRepository := adapters.NewPgGeoZoneRepository(db)

    logger := logrus.NewEntry(logrus.StandardLogger())
    metricsClient := metrics.NoOp{}

	// Depending on the number of arg we are instanciating this before setting value in   app.Application{}
	browseGeoZoneQueryHandler := query.NewBrowseGeoZoneHandler(geoZonesRepository, logger, metricsClient)

	  return app.Application{
        Commands: app.Commands{
			MakeGeoZone: command.NewMakeGeoZoneHandler(geoZonesRepository, logger),
        },
        Queries: app.Queries{
			BrowseGeoZones: browseGeoZoneQueryHandler,
        },
    }
```


***

#### Boilerplate du command handler

Pour détailler un command handler, on lui associe un receiver `struct` `makeScrappingHandler` struct {}, avec un repository lié au modèles.

Si besoin on peut aussi injecter un client api d'un micro services ayant des données requises.  

> Note tu es aussi capable d'utiliser ce genre de code pour réduire la dépendence d'une commande au client http.

```
type GeoZoneMakeModel interface {
	CreateGeoZones(ctx context.Context, body CreateGeoZonesJSONRequestBody, reqEditors ...RequestEditorFn) (*http.Response, error)

}
```


 Voici donc le code : 

```go
package command

import (
	"context"

	"github.com/esgi-immo-scanner/ddd-microservices/internal/asset-manager/domain/geozone"
	"github.com/pkg/errors"
	"github.com/sirupsen/logrus"
)

type MakeGeoZone struct {
	Name string
	Childs []*geozone.GeoZone
}

type MakeGeoZoneHandler interface {
	Handle(ctx context.Context, cmd MakeGeoZone) (*geozone.GeoZone, error)
}

type makeGeoZoneHandler struct {
	geozoneRepo geozone.Repository
}

func NewMakeGeoZoneHandler(
	geozoneRepo geozone.Repository,
	logger *logrus.Entry,
) MakeGeoZoneHandler {
	if geozoneRepo == nil {
		panic("nil geozoneRepo")
	}

	return makeGeoZoneHandler{geozoneRepo: geozoneRepo}
}

func (h makeGeoZoneHandler) Handle(ctx context.Context, cmd MakeGeoZone) (*geozone.GeoZone, error) {
	if cmd.Name == "" {
		return nil, errors.New("empty geozone name")
	}

	newGeoZone := &geozone.GeoZone{
		Name: cmd.Name,
		Childs: cmd.Childs,
	}

	if err := h.geozoneRepo.CreateGeozone(ctx, newGeoZone); err != nil {
		return nil, errors.Wrap(err, "failed to save geozone")
	}

	return newGeoZone, nil
}

```

***

#### Boilerplate du query handler

Voici un exemple de fichier de query handler, nous n'utilisons ici que des requêtes permettant de lire des données avec le repository en fonction des paramètres de la requète.
 
>On note ici que nous ne sommes pas obligé d'ajouter un repository entier mais seulement un module contenant une fonction avec une certaines signature. Dans l'exemple qui va suivre c'est ce code qui le fait `type AssetsSearchModel ...`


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
#### Boilerplate adapter architecture hexagonale

Pour la partie adapter de l'architecture hexagonale :

Comme vu précédemment nous suivons l'interface d'un repository dédié à un model. Celui-ci va donc contenir la logique métier pour lire ou écrire dans la base de données Postgres.

Voici par exemple un fichier de repository `adapters/geozone_pgsql_repository.go` permettant d’implémenter le repository de la geozone définit dans internal/asset-manager/domain/geozone/repository.go.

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
	gormDb *gorm.DB
}

func NewPgGeoZoneRepository(gormDb *gorm.DB) *PgSqlGeoZoneRepository {
	if gormDb == nil {
		panic("missing db")
	}

	return &PgSqlGeoZoneRepository{gormDb: gormDb}
}

func (m PgSqlGeoZoneRepository) Find(ctx context.Context, zoneName string) (*geozone.GeoZone, error) {
	res, err := m.findGeoZone(ctx, zoneName)

	if err != nil {
		return nil, err
	}

	return res, nil
}

func (m PgSqlGeoZoneRepository) findGeoZone(ctx context.Context, name string) (*geozone.GeoZone, error) {
	var data *geozone.GeoZone
	r := m.gormDb.
		Where("name = ?", name).
		Find(&data)

	exists := r.RowsAffected > 0

	if !exists {
		return &geozone.GeoZone{}, errors.New("geozone not found")
	}

	if r.Error != nil {
		return nil, errors.Wrap(r.Error, "unable to check if geozone already exists")
	}

	return data, nil
}

func (m PgSqlGeoZoneRepository) CreateGeozone(
	ctx context.Context,
	toCreate *geozone.GeoZone,
) error {
	if toCreate.Childs == nil {
		toCreate.Childs = []*geozone.GeoZone{}
	}

	var data *geozone.GeoZone
	r := m.gormDb.
		Where("name = ?", toCreate.Name).
		Find(&data)

	exists := r.RowsAffected > 0

	if r.Error != nil {
		return errors.Wrap(r.Error, "unable to check if geozone already exists")
	}

	if !exists {
		m.gormDb.Create(&toCreate)
		return nil
	}

	return errors.Wrap(r.Error, "Geozone already exists")
}
```

***

#### Boilerplate port architecture hexagonale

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

#### Suite du Boilerplate du port de l'architecture hexagonale

Une fois cela fait nous allons générer le code avec un outil externe.
 Le code généré que l'on te ramèneras définira notamment un “type ServerInterface interface” (voir l'exemple). 
Elle regroupe toutes les requêtes que l’on a définie dans notre openapi.yaml à implémenter dans le code en golang.   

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

La méthode que tu auras à coder intègre le traitement des paramètre de la requète, elle ajoute une couche d'authentification et de gestion du rôle utilisateur et enfin appelle la commande ou query. 

>On note la gestion des erreurs pour afficher une réponse cohérente en retour d'api
Voici l'exemple en question adapté pour la méthode `BrowseGeoZones` de `ServerInterface` :

> On note la gestion par défaut de l'utilisateur avec `auth.UserFromCtx(r.Context())` jusqu'au bloc de code à `if user.Role != "user"` que tu n'ajoute que lorsque le use case te demande une gestion particulière des rôles utilisateurs.

```go
func (h HttpServer) CreateGeoZones(w http.ResponseWriter, r *http.Request) {
	var geoZoneRequest CreateGeoZonesJSONRequestBody
	err := json.NewDecoder(r.Body).Decode(&geoZoneRequest)
	if err != nil {
		http.Error(w, "Invalid request body", http.StatusBadRequest)
		return
	}

	// Execute the MakeGeoZone command
	createdGeoZone, err := h.app.Commands.MakeGeoZone.Handle(r.Context(), command.MakeGeoZone{
		Name:   *geoZoneRequest.Name,
		Childs: *geoZoneRequest.Childs,
	})

	if err != nil {
		http.Error(w, "Failed to create GeoZone", http.StatusInternalServerError)
		return
	}

	render.Respond(w, r, createdGeoZone)
}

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

	if geoZones == nil {
		w.WriteHeader(http.StatusNoContent)
	}

	render.Respond(w, r, geoZones)
}```

  Lorsque l’on te demanderas de codé un use case, tu devras bien attendre que l’on te donne cette interface avant de coder les implémentations des requêtes.  


***
#### Mise en route

Tu as maintenant fini de rappeler ton utilisation de ces boilerplates et tu vas te tenir prêt à les utiliser pour de nouveaux use cases. 

Ces uses cases sont tirés d’un l’event storm avec le client, ils se situent bien sur dans un bounded context et prennent la forme d’user stories.

***
#### Mise en route pour un seul boilerplate

Tu as maintenant fini de rappeler ton utilisation des boilerplates sans en prendre en compte certains car ton architecte n'en a pas besoin.

Tu vas te tenir prêt à les utiliser pour de nouveaux use cases. 

Ces uses cases sont tirés d’un l’event storm avec le client, ils se situent bien sur dans un bounded context et prennent la forme d’user stories.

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
