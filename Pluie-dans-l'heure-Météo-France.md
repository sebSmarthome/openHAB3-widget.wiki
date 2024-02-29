Récupération et affichage des informations de prévisions de pluie dans l'heure ([Météo France](https://meteofrance.com/)) avec le [Binding HTTP](https://www.openhab.org/addons/bindings/http/)

<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/Rain_Forecast_One_Hour_List_Item/screenshots/Rain.jpg" width="688" height="408">

***

Source des données : [Météo France](https://meteofrance.com/)

API: `https://rpcache-aa.meteofrance.com/internet2018client/2.0/nowcast/rain?lat=< latitude >&lon=< longitude >&token=__Wj7dVSTjV9YGu1guveLyDq0g7S7TfTjaHBTPTpO0kj8__`

Il semble que le token utilisé soit celui de l'appli iOS, fonctionne très bien chez moi depuis 2020 (récupération des données toutes les 5 minutes).</br>(cf. https://github.com/hacf-fr/meteofrance-api/issues/30</br>https://github.com/hacf-fr/meteofrance-api/blob/master/src/meteofrance_api/const.py#L1-L8 )

***

### Things

Remplacer < latitude > et < longitude > dans l'URL par vos coordonnées

Exemple: `https://rpcache-aa.meteofrance.com/internet2018client/2.0/nowcast/rain?lat=47.237829&lon=6.0240539&token=__Wj7dVSTjV9YGu1guveLyDq0g7S7TfTjaHBTPTpO0kj8__`

[French_Rain_Forecast_One_Hour.things](https://raw.githubusercontent.com/sebSmarthome/openHAB3-widget/main/Wiki_Documents/French_Rain_Forecast_One_Hour/French_Rain_Forecast_One_Hour.things)

```
Thing http:url:Pluie_Dans_LHeure "HTTP Pluie dans l'heure" [ baseURL="https://rpcache-aa.meteofrance.com/internet2018client/2.0/nowcast/rain?lat=< latitude >&lon=< longitude >&token=__Wj7dVSTjV9YGu1guveLyDq0g7S7TfTjaHBTPTpO0kj8__", refresh=300, delay=0 ] {
    Channels:
        Type datetime : Mise_A_Jour "Mise à jour" [ stateTransformation="JSONPATH:$.update_time" ]
        Type datetime : Heure_5mins "5 minutes (heure)" [ stateTransformation="JSONPATH:$.properties.forecast[0].time" ]
        Type number : Indice_5mins "5 minutes (indice)" [ stateTransformation="JSONPATH:$.properties.forecast[0].rain_intensity" ]
        Type number : Indice_10mins "10 minutes (indice)" [ stateTransformation="JSONPATH:$.properties.forecast[1].rain_intensity" ]
        Type number : Indice_15mins "15 minutes (indice)" [ stateTransformation="JSONPATH:$.properties.forecast[2].rain_intensity" ]
        Type number : Indice_20mins "20 minutes (indice)" [ stateTransformation="JSONPATH:$.properties.forecast[3].rain_intensity" ]
        Type number : Indice_25mins "25 minutes (indice)" [ stateTransformation="JSONPATH:$.properties.forecast[4].rain_intensity" ]
        Type number : Indice_30mins "30 minutes (indice)" [ stateTransformation="JSONPATH:$.properties.forecast[5].rain_intensity" ]
        Type number : Indice_40mins "40 minutes (indice)" [ stateTransformation="JSONPATH:$.properties.forecast[6].rain_intensity" ]
        Type number : Indice_50mins "50 minutes (indice)" [ stateTransformation="JSONPATH:$.properties.forecast[7].rain_intensity" ]
        Type datetime : Heure_60mins "60 minutes (heure)" [ stateTransformation="JSONPATH:$.properties.forecast[8].time" ]
        Type number : Indice_60mins "60 minutes (indice)" [ stateTransformation="JSONPATH:$.properties.forecast[8].rain_intensity" ]
    }
```

YAML version

```yaml
UID: http:url:Pluie_Dans_LHeure
label: HTTP Pluie dans l'heure
thingTypeUID: http:url
configuration:
  authMode: BASIC
  ignoreSSLErrors: false
  baseURL: https://rpcache-aa.meteofrance.com/internet2018client/2.0/nowcast/rain?lat=< latitude >&lon=< longitude >&token=__Wj7dVSTjV9YGu1guveLyDq0g7S7TfTjaHBTPTpO0kj8__
  delay: 0
  stateMethod: GET
  refresh: 300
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
  - id: Mise_A_Jour
    channelTypeUID: http:datetime
    label: Mise à jour
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.update_time
  - id: Heure_5mins
    channelTypeUID: http:datetime
    label: 5 minutes (heure)
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.properties.forecast[0].time
  - id: Indice_5mins
    channelTypeUID: http:number
    label: 5 minutes (indice)
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.properties.forecast[0].rain_intensity
  - id: Indice_10mins
    channelTypeUID: http:number
    label: 10 minutes (indice)
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.properties.forecast[1].rain_intensity
  - id: Indice_15mins
    channelTypeUID: http:number
    label: 15 minutes (indice)
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.properties.forecast[2].rain_intensity
  - id: Indice_20mins
    channelTypeUID: http:number
    label: 20 minutes (indice)
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.properties.forecast[3].rain_intensity
  - id: Indice_25mins
    channelTypeUID: http:number
    label: 25 minutes (indice)
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.properties.forecast[4].rain_intensity
  - id: Indice_30mins
    channelTypeUID: http:number
    label: 30 minutes (indice)
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.properties.forecast[5].rain_intensity
  - id: Indice_40mins
    channelTypeUID: http:number
    label: 40 minutes (indice)
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.properties.forecast[6].rain_intensity
  - id: Indice_50mins
    channelTypeUID: http:number
    label: 50 minutes (indice)
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.properties.forecast[7].rain_intensity
  - id: Heure_60mins
    channelTypeUID: http:datetime
    label: 60 minutes (heure)
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.properties.forecast[8].time
  - id: Indice_60mins
    channelTypeUID: http:number
    label: 60 minutes (indice)
    configuration:
      mode: READWRITE
      stateTransformation: JSONPATH:$.properties.forecast[8].rain_intensity

```
***

### Items

[French_Rain_Forecast_One_Hour.items](https://raw.githubusercontent.com/sebSmarthome/openHAB3-widget/main/Wiki_Documents/French_Rain_Forecast_One_Hour/French_Rain_Forecast_One_Hour.items)

```
Group Pluie_dans_lheure "Pluie dans l'heure" <f7:cloud_heavyrain_fill> ["WeatherService"]
DateTime Pluie_dans_lheure_Mise_A_Jour "Mise à Jour" <f7:clock> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Mise_A_Jour", stateDescription=""[pattern="%1$tH:%1$tM"]}
DateTime Pluie_dans_lheure_Heure_5mins "5 minutes (heure)" <f7:clock> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Heure_5mins", stateDescription=""[pattern="%1$tH:%1$tM"]}
Number Pluie_dans_lheure_Indice_5mins "5 minutes (indice)" <f7:cloud_heavyrain_fill> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Indice_5mins"}
Number Pluie_dans_lheure_Indice_10mins "10 minutes (indice)" <f7:cloud_heavyrain_fill> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Indice_10mins"}
Number Pluie_dans_lheure_Indice_15mins "15 minutes (indice)" <f7:cloud_heavyrain_fill> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Indice_15mins"}
Number Pluie_dans_lheure_Indice_20mins "20 minutes (indice)" <f7:cloud_heavyrain_fill> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Indice_20mins"}
Number Pluie_dans_lheure_Indice_25mins "25 minutes (indice)" <f7:cloud_heavyrain_fill> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Indice_25mins"}
Number Pluie_dans_lheure_Indice_30mins "30 minutes (indice)" <f7:cloud_heavyrain_fill> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Indice_30mins"}
Number Pluie_dans_lheure_Indice_40mins "40 minutes (indice)" <f7:cloud_heavyrain_fill> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Indice_40mins"}
Number Pluie_dans_lheure_Indice_50mins "50 minutes (indice)" <f7:cloud_heavyrain_fill> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Indice_50mins"}
DateTime Pluie_dans_lheure_Heure_60mins "60 minutes (heure)" <f7:clock> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Heure_60mins", stateDescription=""[pattern="%1$tH:%1$tM"]}
Number Pluie_dans_lheure_Indice_60mins "60 minutes (indice)" <f7:cloud_heavyrain_fill> (Pluie_dans_lheure) ["Point"] {channel="http:url:Pluie_Dans_LHeure:Indice_60mins"}
String Pluie_dans_lheure_Etat "Etat" <f7:doc_plaintext> (Pluie_dans_lheure) ["Point"]
```

***

### Widget

[Rain_Forecast_One_Hour_List_Item](https://github.com/sebSmarthome/openHAB3-widget/tree/main/List_Item_for_use_with_List_Card/Rain_Forecast_One_Hour_List_Item)

<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/Rain_Forecast_One_Hour_List_Item/screenshots/Rain.jpg" width="344" height="204">
<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/Rain_Forecast_One_Hour_List_Item/screenshots/Rain1.jpg" width="346" height="75">
<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/Rain_Forecast_One_Hour_List_Item/screenshots/Rain2.jpg" width="346" height="75">
<img src="https://github.com/sebSmarthome/openHAB3-widget/raw/main/List_Item_for_use_with_List_Card/Rain_Forecast_One_Hour_List_Item/screenshots/Rain3.jpg" width="346" height="75">