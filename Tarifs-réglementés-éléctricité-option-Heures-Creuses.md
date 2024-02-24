<img src="https://github.com/sebSmarthome/openHAB3-widget/assets/101455541/5919c6f3-3555-482c-bb6d-0f73fd13aeae" width="354" height="273">

***

source des données : [Historique des tarifs réglementés de vente d'électricité pour les consommateurs résidentiels](https://www.data.gouv.fr/fr/datasets/historique-des-tarifs-reglementes-de-vente-delectricite-pour-les-consommateurs-residentiels/)

***

### items:

* PART FIXE TTC
> Number:Currency<br>Unit: EUR<br>stateDescription : %.2f €/mois<br>Prix de l'abonnement annuel, en euros toutes taxes comprises
* PART FIXE HT
> Number:Currency<br>Unit: EUR<br>stateDescription : %.2f €/mois<br>Prix de l'abonnement annuel, en euros hors taxes
* PART VARIABLE HC TTC
> Number:Currency<br>Unit: EUR<br>stateDescription : %.4f €/kWh<br>Prix du kWh consommé en heures creuses, en euros toutes taxes comprises
* PART VARIABLE HC HT
> Number:Currency<br>Unit: EUR<br>stateDescription : %.4f €/kWh<br>Prix du kWh consommé en heures creuses, en euros hors taxes
* PART VARIABLE HP TTC
> Number:Currency<br>Unit: EUR<br>stateDescription : %.4f €/kWh<br>Prix du kWh consommé en heures pleines, en euros toutes taxes comprises
* PART VARIABLE HP HT
> Number:Currency<br>Unit: EUR<br>stateDescription : %.4f €/kWh<br>Prix du kWh consommé en heures pleines, en euros hors taxes
* DATE
> DateTime<br>stateDescription : %1$te %1$tB %1$tY<br>Début de validité du tarif
* Puissance souscrite (puissance souscrite du point de livraison)

***

### Nœuds Node-RED supplémentaire

* [iglass-logic-nodes](https://flows.nodered.org/node/iglass-logic-nodes)
* [node-red-contrib-openhab3](https://flows.nodered.org/node/node-red-contrib-openhab3)

![TarifsNodeRed](https://github.com/sebSmarthome/openHAB3-widget/assets/101455541/cf97c03f-cb3f-4a1f-95ba-0ab4a7e34732)

***

### Flow Node-RED

[flows.json](https://github.com/sebSmarthome/openHAB3-widget/files/14393432/flows.json)