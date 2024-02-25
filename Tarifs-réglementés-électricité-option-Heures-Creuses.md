Flow Node-RED et widget pour affichage des tarifs réglementés (abonnement Heures creuses/Heures pleines)<br>- choix de la puissance d'abonnement

<img src="https://github.com/sebSmarthome/openHAB3-widget/assets/101455541/5919c6f3-3555-482c-bb6d-0f73fd13aeae" width="354" height="273">

***

source des données : [Historique des tarifs réglementés de vente d'électricité pour les consommateurs résidentiels](https://www.data.gouv.fr/fr/datasets/historique-des-tarifs-reglementes-de-vente-delectricite-pour-les-consommateurs-residentiels/)

***

### items:

* PART FIXE TTC - Prix de l'abonnement mensuel, en euros toutes taxes comprises
> Number:Currency<br>Unit: EUR<br>stateDescription : %.2f €/mois
* PART FIXE HT - Prix de l'abonnement mensuel, en euros hors taxes
> Number:Currency<br>Unit: EUR<br>stateDescription : %.2f €/mois
* PART VARIABLE HC TTC - Prix du kWh consommé en heures creuses, en euros toutes taxes comprises
> Number:Currency<br>Unit: EUR<br>stateDescription : %.4f €/kWh
* PART VARIABLE HC HT - Prix du kWh consommé en heures creuses, en euros hors taxes
> Number:Currency<br>Unit: EUR<br>stateDescription : %.4f €/kWh
* PART VARIABLE HP TTC - Prix du kWh consommé en heures pleines, en euros toutes taxes comprises
> Number:Currency<br>Unit: EUR<br>stateDescription : %.4f €/kWh
* PART VARIABLE HP HT - Prix du kWh consommé en heures pleines, en euros hors taxes
> Number:Currency<br>Unit: EUR<br>stateDescription : %.4f €/kWh
* DATE - Début de validité du tarif
> DateTime<br>stateDescription : %1$te %1$tB %1$tY
* Puissance souscrite - puissance souscrite du point de livraison
> Number<br>commandDescription:
>
> - options: 6=6kVA,9=9kVA,12=12kVA,15=15kVA,18=18kVA,24=24kVA,30=30kVA,36=36kVA
>
> stateDescription:
> -  options: 6=6kVA,9=9kVA,12=12kVA,15=15kVA,18=18kVA,24=24kVA,30=30kVA,36=36kVA

***

### Widget

[frs_TarifsHC_Elec_list_item](https://github.com/sebSmarthome/openHAB3-widget/tree/main/List_Item_for_use_with_List_Card/TarifsHC_Electricity_List_Item)

```yaml
uid: frs_TarifsHC_Elec_list_item
tags:
  - list
props:
  parameters:
    - default: Tarif Réglementé
      description: Header Title
      label: Title
      name: HeaderTitle
      required: false
      type: TEXT
    - context: item
      description: Tarif PART FIXE HT
      label: Item
      name: PART_FIXE_HT_item
      required: false
      type: TEXT
    - context: item
      description: Tarif PART FIXE TTC
      label: Item
      name: PART_FIXE_TTC_item
      required: false
      type: TEXT
    - context: item
      description: Tarif Heures creuses HT
      label: Item
      name: HC_HT_item
      required: false
      type: TEXT
    - context: item
      description: Tarif Heures creuses TTC
      label: Item
      name: HC_TTC_item
      required: false
      type: TEXT
    - context: item
      description: Tarif Heures pleines HT
      label: Item
      name: HP_HT_item
      required: false
      type: TEXT
    - context: item
      description: Tarif Heures pleines TTC
      label: Item
      name: HP_TTC_item
      required: false
      type: TEXT
    - context: item
      description: Date debut
      label: Item
      name: Date_item
      required: false
      type: TEXT
    - context: item
      description: Puissance Souscrite
      label: Item
      name: Puissance_Souscrite_item
      required: false
      type: TEXT
  parameterGroups: []
timestamp: Feb 24, 2024, 11:18:30 AM
component: oh-list-item
config:
  after: =@props.Puissance_Souscrite_item
  icon: f7:money_euro
  style:
    --f7-list-item-after-font-size: 16px
    --f7-list-item-after-text-color: "=themeOptions.dark === 'dark' ?
      'rgb(180,180,180)' : 'rgb(80,80,80)'"
  subtitle: ="30A - mono"
  title: =props.HeaderTitle
slots:
  accordion:
    - component: f7-list
      config:
        mediaList: true
        style:
          background-color: "=themeOptions.dark === 'dark' ? 'rgb(35, 35, 35)' : 'rgb(247,
            247, 247)'"
      slots:
        default:
          - component: oh-label-item
            config:
              after: =@props.PART_FIXE_TTC_item
              mediaList: true
              style:
                --f7-list-item-after-font-size: 15px
                --f7-list-item-after-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
                --f7-list-item-subtitle-font-size: 14px
                --f7-list-item-subtitle-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
                --f7-list-item-title-font-size: 15px
                --f7-list-item-title-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
              subtitle: =@props.PART_FIXE_HT_item + " HT"
              title: ="Abonnement"
          - component: oh-label-item
            config:
              after: =@props.HC_TTC_item
              mediaList: true
              style:
                --f7-list-item-after-font-size: 15px
                --f7-list-item-after-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
                --f7-list-item-subtitle-font-size: 14px
                --f7-list-item-subtitle-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
                --f7-list-item-title-font-size: 15px
                --f7-list-item-title-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
              subtitle: =@props.HC_HT_item + " HT"
              title: ="Conso heures creuses"
          - component: oh-label-item
            config:
              after: =@props.HP_TTC_item
              mediaList: true
              style:
                --f7-list-item-after-font-size: 15px
                --f7-list-item-after-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
                --f7-list-item-subtitle-font-size: 14px
                --f7-list-item-subtitle-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
                --f7-list-item-title-font-size: 15px
                --f7-list-item-title-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
              subtitle: =@props.HP_HT_item + " HT"
              title: ="Conso heures pleines"
          - component: oh-label-item
            config:
              action: options
              actionItem: =props.Puissance_Souscrite_item
              item: =props.Puissance_Souscrite_item
              mediaList: false
              style:
                --f7-list-item-after-font-size: 15px
                --f7-list-item-after-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
                --f7-list-item-title-font-size: 15px
                --f7-list-item-title-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
              title: ="Puissance souscrite"
          - component: oh-label-item
            config:
              after: =@props.Date_item
              mediaList: false
              style:
                --f7-list-item-after-font-size: 15px
                --f7-list-item-after-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
                --f7-list-item-title-font-size: 15px
                --f7-list-item-title-text-color: "=themeOptions.dark === 'dark' ?
                  'rgb(180,180,180)' : 'rgb(100,100,100)'"
              title: ="Tarifs en vigueur depuis le:"
```

### Nœuds Node-RED supplémentaire

* [iglass-logic-nodes](https://flows.nodered.org/node/iglass-logic-nodes)
* [node-red-contrib-openhab3](https://flows.nodered.org/node/node-red-contrib-openhab3)

***

### Flow Node-RED

![TarifsNodeRed](https://github.com/sebSmarthome/openHAB3-widget/assets/101455541/cf97c03f-cb3f-4a1f-95ba-0ab4a7e34732)

[flows.json](https://github.com/sebSmarthome/openHAB3-widget/files/14393432/flows.json)
