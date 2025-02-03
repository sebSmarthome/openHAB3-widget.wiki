[Mise à jour] 29/09/24 - Utilisation nouvelle API

Nos nappes phréatiques sont basses, nous devons tous faire attention à notre consommation d’eau. Avec [VigiEau](https://vigieau.gouv.fr/) rester informé sur votre situation locale

Récupération des informations avec le [Binding HTTP](https://www.openhab.org/addons/bindings/http/)
* [Things](https://github.com/sebSmarthome/openHAB3-widget/wiki/VigiEau-restrictions-d'eau#things)
* [Items](https://github.com/sebSmarthome/openHAB3-widget/wiki/VigiEau-restrictions-d'eau#items)
* [Rule](https://github.com/sebSmarthome/openHAB3-widget/wiki/VigiEau-restrictions-d'eau#rule)
* [Widget](https://github.com/sebSmarthome/openHAB3-widget/wiki/VigiEau-restrictions-d'eau#widget)

<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/VigiEau_List_Item/screenshots/vigieau1.jpg" width="443" height="283">

***

Source des données : [Donnée Sécheresse - Propluvia](https://www.data.gouv.fr/fr/datasets/donnee-secheresse-vigieau/)

Exemple API : `https://api.vigieau.gouv.fr/api/zones?lon=3.16265&lat=43.37829&commune=34148&profil=exploitation&zoneType=SUP`

[Github API](https://github.com/MTES-MCT/vigieau-api)

#### Paramètres de la requête

| Nom du paramètre | Description |
| --- | --- |
| `lon`, `lat` | Coordonnées du lieu dont on veut récupérer la réglementation applicable |
| `commune` | Code INSEE de la commune de rattachement |
| `profil` | Catégorie d’usager à prendre en compte pour la liste des restrictions en vigueur (`particulier`, `exploitation`, `collectivite`, `entreprise`) |
| `zoneType` | Type d'eau (classé par zone) sur lequel s'applique les restrictions (`SUP`, `SOU`, `AEP`). Si non renseigné, renvoie toutes les zones. |

***

### Things

Dans l'URL remplacer
* < latitude > et < longitude > par les coordonnées du lieu dont on veut récupérer la réglementation applicable
* < code insee > par le code INSEE de la commune de rattachement
* < profil > par la Catégorie d’usager à prendre en compte pour la liste des restrictions en vigueur `particulier`, `exploitation`, `collectivite`, `entreprise`
* < zoneType > par le Type d'eau (classé par zone) sur lequel s'applique les restrictions en vigueur `SUP` Robinet, `SOU` Cours d'eau & Rivière, `AEP` Nappes.

[French_VigiEau.things](https://github.com/sebSmarthome/openHAB3-widget/blob/main/Wiki_Documents/French_VigiEau/French_VigiEau.things)

```
Thing http:url:VigiEau "https://api.vigieau.gouv.fr/api/zones?lon=< latitude >&lat=< longitude >&commune=< code insee >&profil=< profil >&zoneType=< zone Type >", refresh=43200, delay=0 ] {
    Channels:
        Type datetime : Debut_validite "Début validité" [ stateTransformation="JSONPATH:$.arrete.dateDebutValidite" ]
        Type datetime : Fin_validite "Fin validité" [ stateTransformation="JSONPATH:$.arrete.dateFinValidite" ]
        Type string : Niveau_Alerte "Niveau Alerte" [ stateTransformation="JSONPATH:$.niveauGravite" ]
        Type string : Arrete_restriction "Arrêté de restriction" [ stateTransformation="JSONPATH:$.arrete.cheminFichier" ]
        Type string : Arrete_cadre_prefectoral "Arrêté cadre préfectoral" [ stateTransformation="JSONPATH:$.arrete.cheminFichierArreteCadre" ]
    }
```

YAML version

```yaml
UID: http:url:VigiEau
label: HTTP VigiEau
thingTypeUID: http:url
configuration:
  authMode: BASIC
  ignoreSSLErrors: false
  baseURL: https://api.vigieau.gouv.fr/api/zones?lon=< latitude >&lat=< longitude >&commune=< code insee >&profil=< profil >&zoneType=< zone Type >
  delay: 0
  stateMethod: GET
  refresh: 43100
  commandMethod: GET
  timeout: 3000
  bufferSize: 2048
channels:
  - id: last-failure
    channelTypeUID: http:request-date-time
    label: Last Failure
    configuration: {}
  - id: last-success
    channelTypeUID: http:request-date-time
    label: Last Success
    configuration: {}
  - id: Debut_validite
    channelTypeUID: http:datetime
    label: Début validité
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.arrete.dateDebutValidite
  - id: Fin_validite
    channelTypeUID: http:datetime
    label: Fin validité
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.arrete.dateFinValidite
  - id: Niveau_Alerte
    channelTypeUID: http:string
    label: Niveau Alerte
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.niveauGravite
  - id: Arrete_restriction
    channelTypeUID: http:string
    label: Arrêté de restriction
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.arrete.cheminFichier
  - id: Arrete_cadre_prefectoral
    channelTypeUID: http:string
    label: Arrêté cadre préfectoral
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.arrete.cheminFichierArreteCadre
```

***

### Items

[French_VigiEau.items](https://raw.githubusercontent.com/sebSmarthome/openHAB3-widget/main/Wiki_Documents/French_VigiEau/French_VigiEau.items)

```
Group VigiEau "VigiEau" <vigieau> ["WebService"] {listWidget="oh-list-item" [subtitle="=@'VigiEau_Niveau_Alerte'", title="VigiEau", icon="vigieau"]}
DateTime VigiEau_Debut_validite "Début validité" <f7:calendar> (VigiEau) ["Point"] {channel="http:url:VigiEau:Debut_validite", stateDescription=""[pattern="%1$te %1$tb"]}
DateTime VigiEau_Fin_validite "Fin validité" <f7:calendar> (VigiEau) ["Point"] {channel="http:url:VigiEau:Fin_validite", stateDescription=""[pattern="%1$te %1$tb"]}
String VigiEau_Niveau_Alerte "Niveau Alerte" <f7:drop_triangle_fill> (VigiEau) ["Point"] {channel="http:url:VigiEau:Niveau_Alerte"}
String VigiEau_Arrete_restriction "Arrêté de restriction" <f7:doc_plaintext> (VigiEau) ["Point"] {channel="http:url:VigiEau:Arrete_restriction"}
String VigiEau_Arrete_cadre_prefectoral "Arrêté cadre préfectoral" <f7:doc_plaintext> (VigiEau) ["Point"] {channel="http:url:VigiEau:Arrete_cadre_prefectoral"}
```

***

### Rule

[French_VigiEau(Rules).yaml](https://raw.githubusercontent.com/sebSmarthome/openHAB3-widget/main/Wiki_Documents/French_VigiEau/French_VigiEau(Rules).yaml)

```
configuration: {}
triggers:
  - id: "1"
    configuration:
      thingUID: http:url:VigiEau
      status: UNKNOWN
    type: core.ThingStatusUpdateTrigger
conditions: []
actions:
  - inputs: {}
    id: "2"
    configuration:
      itemName: VigiEau_Niveau_Alerte
      state: Aucune restriction
    type: core.ItemStateUpdateAction
  - inputs: {}
    id: "3"
    configuration:
      itemName: VigiEau_Arrete_cadre_prefectoral
      state: Aucune restriction
    type: core.ItemStateUpdateAction
  - inputs: {}
    id: "4"
    configuration:
      itemName: VigiEau_Arrete_restriction
      state: Aucune restriction
    type: core.ItemStateUpdateAction
```

***

### Widget

[VigiEau_List_Item](https://github.com/sebSmarthome/openHAB3-widget/tree/main/List_Item_for_use_with_List_Card/VigiEau_List_Item)

<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/VigiEau_List_Item/screenshots/vigieau.jpg" width="468" height="75">
<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/VigiEau_List_Item/screenshots/vigieau3.jpg" width="491" height="77">
<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/VigiEau_List_Item/screenshots/vigieau.gif" width="455" height="73">
<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/VigiEau_List_Item/screenshots/vigieau1.gif" width="455" height="73">

<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/VigiEau_List_Item/screenshots/vigieau2.jpg" width="445" height="286">
<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/VigiEau_List_Item/screenshots/vigieau4.jpg" width="472" height="282">