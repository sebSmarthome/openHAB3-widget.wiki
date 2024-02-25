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

### Nœuds Node-RED supplémentaire

* [iglass-logic-nodes](https://flows.nodered.org/node/iglass-logic-nodes)
* [node-red-contrib-openhab3](https://flows.nodered.org/node/node-red-contrib-openhab3)

![TarifsNodeRed](https://github.com/sebSmarthome/openHAB3-widget/assets/101455541/cf97c03f-cb3f-4a1f-95ba-0ab4a7e34732)

***

### Flow Node-RED

[flows.json](https://github.com/sebSmarthome/openHAB3-widget/files/14393432/flows.json)