Flow Node-RED et widget pour affichage des tarifs réglementés (abonnement Base)<br>Choix de la puissance souscrite (3kVA-6kVA-9kVA-12kVA-15kVA)

<img src="https://raw.githubusercontent.com/sebSmarthome/openHAB3-widget/main/List_Item_for_use_with_List_Card/TarifsBase_Electricity_List_Item/screenshots/tarifsbase.jpg" width="369" height="287">

***

Source des données : [Historique des tarifs réglementés de vente d'électricité pour les consommateurs résidentiels](https://www.data.gouv.fr/fr/datasets/historique-des-tarifs-reglementes-de-vente-delectricite-pour-les-consommateurs-residentiels/)

***

### Items

[Tarifs_Base_Electricity.items](https://raw.githubusercontent.com/sebSmarthome/openHAB3-widget/main/Node-RED_Flows/Tarifs_Base_Electricity/Tarifs_Base_Electricity.items)

* **Tarifs_Base_PART_FIXE_TTC** - Prix de l'abonnement mensuel, en euros toutes taxes comprises
<br>Number:Currency<br>Unit: EUR<br>stateDescription : %.2f €/mois
* **Tarifs_Base_PART_FIXE_HT** - Prix de l'abonnement mensuel, en euros hors taxes
<br>Number:Currency<br>Unit: EUR<br>stateDescription : %.2f €/mois
* **Tarifs_Base_PART_VARIABLE_TTC** - Prix du kWh consommé, en euros toutes taxes comprises
<br>Number:Currency<br>Unit: EUR<br>stateDescription : %.4f €/kWh
* **Tarifs_Base_PART_VARIABLE_HT** - Prix du kWh consommé, en euros hors taxes
<br>Number:Currency<br>Unit: EUR<br>stateDescription : %.4f €/kWh
* **Tarifs_Base_Date** - Début de validité du tarif
<br>DateTime<br>stateDescription : %1$te %1$tB %1$tY
* **Tarifs_Base_Puissance_souscrite** - puissance souscrite du point de livraison
<br>Number<br>commandDescription: options: 3=3kVA,6=6kVA,9=9kVA,12=12kVA,15=15kVA
<br>stateDescription: options: 3=3kVA,6=6kVA,9=9kVA,12=12kVA,15=15kVA

```
Group Electricite_Tarifs_Base
Number:Currency Tarifs_Base_PART_FIXE_HT "Abonnement HT" <f7:money_euro> (Electricite_Tarifs_Base) {unit="EUR", stateDescription=""[pattern="%.2f €"]}
Number:Currency Tarifs_Base_PART_FIXE_TTC "Abonnement TTC" <f7:money_euro> (Electricite_Tarifs_Base) {unit="EUR", stateDescription=""[pattern="%.2f €"]}
Number:Currency Tarifs_Base_PART_VARIABLE_HT "Consommation HT" <f7:money_euro> (Electricite_Tarifs_Base) {unit="EUR", stateDescription=""[pattern="%.4f €"]}
Number:Currency Tarifs_Base_PART_VARIABLE_TTC "Consommation TTC" <f7:money_euro> (Electricite_Tarifs_Base) {unit="EUR", stateDescription=""[pattern="%.4f €"]}
DateTime Tarifs_Base_Date "Début validité tarif" <f7:calendar_today> (Electricite_Tarifs_Base) {stateDescription=""[pattern="%1$te %1$tB %1$tY"]}
Number Tarifs_Base_Puissance_souscrite "Puissance souscrite" <f7:bolt_fill> (Electricite_Tarifs_Base) {stateDescription=""[options="3=3kVA,6=6kVA,9=9kVA,12=12kVA,15=15kVA"], commandDescription=""[options="3=3kVA,6=6kVA,9=9kVA,12=12kVA,15=15kVA"]}
```

***

### Widget

[frs_Tarifs_Base_Elec_list_item](https://github.com/sebSmarthome/openHAB3-widget/tree/main/List_Item_for_use_with_List_Card/TarifsBase_Electricity_List_Item)

***

### Nœuds Node-RED

* [iglass-logic-nodes](https://flows.nodered.org/node/iglass-logic-nodes)
* [node-red-contrib-openhab3](https://flows.nodered.org/node/node-red-contrib-openhab3)

***

### Flow Node-RED

![TarifsBaseNodeRed](https://raw.githubusercontent.com/sebSmarthome/openHAB3-widget/main/Node-RED_Flows/Tarifs_Base_Electricity/TarifsBaseNodeRed.jpg)

[Tarifs_Base_Electricity.json](https://raw.githubusercontent.com/sebSmarthome/openHAB3-widget/main/Node-RED_Flows/Tarifs_Base_Electricity/Tarifs_Base_Electricity.json)

```json
[
    {
        "id": "e9e79312e070d9ae",
        "type": "tab",
        "label": "tarifs Base",
        "disabled": false,
        "info": "",
        "env": []
    },
    {
        "id": "a326dc600314b6b6",
        "type": "http request",
        "z": "e9e79312e070d9ae",
        "name": "",
        "method": "GET",
        "ret": "txt",
        "paytoqs": "ignore",
        "url": "https://www.data.gouv.fr/fr/datasets/r/c13d05e5-9e55-4d03-bf7e-042a2ade7e49",
        "tls": "",
        "persist": false,
        "proxy": "",
        "insecureHTTPParser": false,
        "authType": "",
        "senderr": false,
        "headers": [],
        "x": 310,
        "y": 280,
        "wires": [
            [
                "2001024eab5e102b"
            ]
        ]
    },
    {
        "id": "cfbef1c7719d97f1",
        "type": "inject",
        "z": "e9e79312e070d9ae",
        "name": "",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "topic",
                "vt": "str"
            }
        ],
        "repeat": "",
        "crontab": "00 00 * * 1,2,3,4,5",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "x": 110,
        "y": 280,
        "wires": [
            [
                "a326dc600314b6b6"
            ]
        ]
    },
    {
        "id": "2001024eab5e102b",
        "type": "csv",
        "z": "e9e79312e070d9ae",
        "name": "",
        "sep": ";",
        "hdrin": true,
        "hdrout": "none",
        "multi": "mult",
        "ret": "\\n",
        "temp": "",
        "skip": "0",
        "strings": true,
        "include_empty_strings": "",
        "include_null_values": "",
        "x": 450,
        "y": 280,
        "wires": [
            [
                "dd97c7f4b946f712"
            ]
        ]
    },
    {
        "id": "dd97c7f4b946f712",
        "type": "sort",
        "z": "e9e79312e070d9ae",
        "name": "",
        "order": "ascending",
        "as_num": true,
        "target": "payload",
        "targetType": "msg",
        "msgKey": "payload",
        "msgKeyType": "elem",
        "seqKey": "payload",
        "seqKeyType": "msg",
        "x": 570,
        "y": 280,
        "wires": [
            [
                "aee9a2d615db54b7",
                "2b2127719404b00f",
                "ad500e163db972f8",
                "d552414a8be37068",
                "a5f3eccdf0a96468",
                "461a6bfa5e7edc21"
            ]
        ]
    },
    {
        "id": "aee9a2d615db54b7",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": "Date",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "payload[0].DATE_DEBUT",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 1230,
        "y": 280,
        "wires": [
            [
                "ad050a034eae31ee"
            ]
        ]
    },
    {
        "id": "511191a8d6b7a5e0",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": "PART_FIXE_HT",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "payload.PART_FIXE_HT",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 1260,
        "y": 340,
        "wires": [
            [
                "acc9fc25a423034f"
            ]
        ]
    },
    {
        "id": "1549c9475f38feb1",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": "PART_FIXE_TTC",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "payload.PART_FIXE_TTC",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 1270,
        "y": 400,
        "wires": [
            [
                "95b15ab231d9e625"
            ]
        ]
    },
    {
        "id": "af5e4acbcdc0cade",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": "PART_VARIABLE_HT",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "payload.PART_VARIABLE_HT",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 1280,
        "y": 460,
        "wires": [
            [
                "33b7e123d7405a9d"
            ]
        ]
    },
    {
        "id": "833e8b10189dd866",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": "PART_VARIABLE_TTC",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "payload.PART_VARIABLE_TTC",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 1290,
        "y": 520,
        "wires": [
            [
                "d8a767ffb3dadc5d"
            ]
        ]
    },
    {
        "id": "c3ab3f93c102b3f8",
        "type": "openhab2-out2",
        "z": "e9e79312e070d9ae",
        "name": "",
        "controller": "e34e734bacc49f32",
        "itemname": "Tarifs_Base_Date",
        "topic": "ItemCommand",
        "payload": "",
        "onlywhenchanged": false,
        "x": 1820,
        "y": 280,
        "wires": [
            []
        ]
    },
    {
        "id": "ad050a034eae31ee",
        "type": "moment",
        "z": "e9e79312e070d9ae",
        "name": "",
        "topic": "",
        "input": "",
        "inputType": "msg",
        "inTz": "Europe/Paris",
        "adjAmount": 0,
        "adjType": "days",
        "adjDir": "add",
        "format": "",
        "locale": "fr-FR",
        "output": "",
        "outputType": "msg",
        "outTz": "Europe/Paris",
        "x": 1540,
        "y": 280,
        "wires": [
            [
                "c3ab3f93c102b3f8"
            ]
        ]
    },
    {
        "id": "fa9d2fdc2b853f90",
        "type": "openhab2-out2",
        "z": "e9e79312e070d9ae",
        "name": "",
        "controller": "e34e734bacc49f32",
        "itemname": "Tarifs_Base_PART_FIXE_HT",
        "topic": "ItemCommand",
        "payload": "",
        "onlywhenchanged": false,
        "x": 1860,
        "y": 340,
        "wires": [
            []
        ]
    },
    {
        "id": "2a97fe926bae24cf",
        "type": "openhab2-out2",
        "z": "e9e79312e070d9ae",
        "name": "",
        "controller": "e34e734bacc49f32",
        "itemname": "Tarifs_Base_PART_FIXE_TTC",
        "topic": "ItemCommand",
        "payload": "",
        "onlywhenchanged": false,
        "x": 1860,
        "y": 400,
        "wires": [
            []
        ]
    },
    {
        "id": "4b4b00183cd576ac",
        "type": "function",
        "z": "e9e79312e070d9ae",
        "name": "string to number",
        "func": "//read payload\nvar stringValue = msg.payload;\n\n//convert string to float to 2 decimal places\nvar floatValue = parseFloat(stringValue).toFixed(2);\nvar moisValue = Number(floatValue)/12\n//set and return payload\nmsg.payload = moisValue.toFixed(2);\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1640,
        "y": 340,
        "wires": [
            [
                "fa9d2fdc2b853f90"
            ]
        ]
    },
    {
        "id": "b2802cd3243db0b0",
        "type": "function",
        "z": "e9e79312e070d9ae",
        "name": "string to number",
        "func": "//read payload\nvar stringValue = msg.payload;\n\n//convert string to float to 2 decimal places\nvar floatValue = parseFloat(stringValue).toFixed(2);\nvar moisValue = Number(floatValue) / 12;\n//set and return payload\nmsg.payload = moisValue.toFixed(2);\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1640,
        "y": 400,
        "wires": [
            [
                "2a97fe926bae24cf"
            ]
        ]
    },
    {
        "id": "95b15ab231d9e625",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": ", to .",
        "rules": [
            {
                "t": "change",
                "p": "payload",
                "pt": "msg",
                "from": ",",
                "fromt": "str",
                "to": ".",
                "tot": "str"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 1490,
        "y": 400,
        "wires": [
            [
                "b2802cd3243db0b0"
            ]
        ]
    },
    {
        "id": "acc9fc25a423034f",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": ", to .",
        "rules": [
            {
                "t": "change",
                "p": "payload",
                "pt": "msg",
                "from": ",",
                "fromt": "str",
                "to": ".",
                "tot": "str"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 1490,
        "y": 340,
        "wires": [
            [
                "4b4b00183cd576ac"
            ]
        ]
    },
    {
        "id": "33b7e123d7405a9d",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": ", to .",
        "rules": [
            {
                "t": "change",
                "p": "payload",
                "pt": "msg",
                "from": ",",
                "fromt": "str",
                "to": ".",
                "tot": "str"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 1490,
        "y": 460,
        "wires": [
            [
                "9e19dd48800e3e41"
            ]
        ]
    },
    {
        "id": "d8a767ffb3dadc5d",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": ", to .",
        "rules": [
            {
                "t": "change",
                "p": "payload",
                "pt": "msg",
                "from": ",",
                "fromt": "str",
                "to": ".",
                "tot": "str"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 1490,
        "y": 520,
        "wires": [
            [
                "040f941b990e89af"
            ]
        ]
    },
    {
        "id": "9e19dd48800e3e41",
        "type": "function",
        "z": "e9e79312e070d9ae",
        "name": "string to number",
        "func": "//read payload\nvar stringValue = msg.payload;\n\n//convert string to float to 2 decimal places\nvar floatValue = parseFloat(stringValue).toFixed(4);\n\n//set and return payload\nmsg.payload = floatValue;\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1640,
        "y": 460,
        "wires": [
            [
                "d66a7b7e64ecf277"
            ]
        ]
    },
    {
        "id": "040f941b990e89af",
        "type": "function",
        "z": "e9e79312e070d9ae",
        "name": "string to number",
        "func": "//read payload\nvar stringValue = msg.payload;\n\n//convert string to float to 2 decimal places\nvar floatValue = parseFloat(stringValue).toFixed(4);\n\n//set and return payload\nmsg.payload = floatValue;\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 1640,
        "y": 520,
        "wires": [
            [
                "2e0b86a2c003bd2d"
            ]
        ]
    },
    {
        "id": "d66a7b7e64ecf277",
        "type": "openhab2-out2",
        "z": "e9e79312e070d9ae",
        "name": "",
        "controller": "e34e734bacc49f32",
        "itemname": "Tarifs_Base_PART_VARIABLE_HT",
        "topic": "ItemCommand",
        "payload": "",
        "onlywhenchanged": false,
        "x": 1880,
        "y": 460,
        "wires": [
            []
        ]
    },
    {
        "id": "2e0b86a2c003bd2d",
        "type": "openhab2-out2",
        "z": "e9e79312e070d9ae",
        "name": "",
        "controller": "e34e734bacc49f32",
        "itemname": "Tarifs_Base_PART_VARIABLE_TTC",
        "topic": "ItemCommand",
        "payload": "",
        "onlywhenchanged": false,
        "x": 1880,
        "y": 520,
        "wires": [
            []
        ]
    },
    {
        "id": "85d4587bfb726a0e",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": "3kVA",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "payload[4]",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 990,
        "y": 320,
        "wires": [
            [
                "511191a8d6b7a5e0",
                "1549c9475f38feb1",
                "af5e4acbcdc0cade",
                "833e8b10189dd866"
            ]
        ]
    },
    {
        "id": "0b4fadf7ef58cc81",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": "15kVA",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "payload[0]",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 990,
        "y": 560,
        "wires": [
            [
                "833e8b10189dd866",
                "af5e4acbcdc0cade",
                "1549c9475f38feb1",
                "511191a8d6b7a5e0"
            ]
        ]
    },
    {
        "id": "c37bf64dc4c6257e",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": "12kVA",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "payload[1]",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 990,
        "y": 500,
        "wires": [
            [
                "833e8b10189dd866",
                "af5e4acbcdc0cade",
                "1549c9475f38feb1",
                "511191a8d6b7a5e0"
            ]
        ]
    },
    {
        "id": "4c23054fe6e42dc0",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": "9kVA",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "payload[2]",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 990,
        "y": 440,
        "wires": [
            [
                "833e8b10189dd866",
                "af5e4acbcdc0cade",
                "1549c9475f38feb1",
                "511191a8d6b7a5e0"
            ]
        ]
    },
    {
        "id": "ba07132fe01c0852",
        "type": "change",
        "z": "e9e79312e070d9ae",
        "name": "6kVA",
        "rules": [
            {
                "t": "set",
                "p": "payload",
                "pt": "msg",
                "to": "payload[3]",
                "tot": "msg"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 990,
        "y": 380,
        "wires": [
            [
                "511191a8d6b7a5e0",
                "1549c9475f38feb1",
                "af5e4acbcdc0cade",
                "833e8b10189dd866"
            ]
        ]
    },
    {
        "id": "afdb08d2fc0f5a9a",
        "type": "openhab2-in2",
        "z": "e9e79312e070d9ae",
        "name": "",
        "controller": "e34e734bacc49f32",
        "itemname": "Tarifs_Base_Puissance_souscrite",
        "topic": "",
        "initialstate": true,
        "whenupdated": false,
        "whencommand": true,
        "whenchanged": false,
        "changedfrom": "",
        "changedto": "",
        "x": 170,
        "y": 540,
        "wires": [
            [
                "a326dc600314b6b6",
                "954c134a21adc48f"
            ]
        ]
    },
    {
        "id": "954c134a21adc48f",
        "type": "iGlass-logic-variable-set",
        "z": "e9e79312e070d9ae",
        "name": "",
        "variableConfig": "49e2d5c72b801c1b",
        "variableName": "puissance",
        "x": 520,
        "y": 540,
        "wires": []
    },
    {
        "id": "2b2127719404b00f",
        "type": "iGlass-logic-variable-condition",
        "z": "e9e79312e070d9ae",
        "name": "",
        "variableConfig": "49e2d5c72b801c1b",
        "variableName": "puissance",
        "conditionOperator": "eq",
        "conditionValue": "6",
        "conditionValueType": "num",
        "x": 820,
        "y": 380,
        "wires": [
            [
                "ba07132fe01c0852"
            ]
        ]
    },
    {
        "id": "ad500e163db972f8",
        "type": "iGlass-logic-variable-condition",
        "z": "e9e79312e070d9ae",
        "name": "",
        "variableConfig": "49e2d5c72b801c1b",
        "variableName": "puissance",
        "conditionOperator": "eq",
        "conditionValue": "9",
        "conditionValueType": "num",
        "x": 820,
        "y": 440,
        "wires": [
            [
                "4c23054fe6e42dc0"
            ]
        ]
    },
    {
        "id": "d552414a8be37068",
        "type": "iGlass-logic-variable-condition",
        "z": "e9e79312e070d9ae",
        "name": "",
        "variableConfig": "49e2d5c72b801c1b",
        "variableName": "puissance",
        "conditionOperator": "eq",
        "conditionValue": "12",
        "conditionValueType": "num",
        "x": 830,
        "y": 500,
        "wires": [
            [
                "c37bf64dc4c6257e"
            ]
        ]
    },
    {
        "id": "a5f3eccdf0a96468",
        "type": "iGlass-logic-variable-condition",
        "z": "e9e79312e070d9ae",
        "name": "",
        "variableConfig": "49e2d5c72b801c1b",
        "variableName": "puissance",
        "conditionOperator": "eq",
        "conditionValue": "15",
        "conditionValueType": "num",
        "x": 830,
        "y": 560,
        "wires": [
            [
                "0b4fadf7ef58cc81"
            ]
        ]
    },
    {
        "id": "461a6bfa5e7edc21",
        "type": "iGlass-logic-variable-condition",
        "z": "e9e79312e070d9ae",
        "name": "",
        "variableConfig": "49e2d5c72b801c1b",
        "variableName": "puissance",
        "conditionOperator": "eq",
        "conditionValue": "3",
        "conditionValueType": "num",
        "x": 820,
        "y": 320,
        "wires": [
            [
                "85d4587bfb726a0e"
            ]
        ]
    },
    {
        "id": "e34e734bacc49f32",
        "type": "openhab2-controller2",
        "name": "openhab3",
        "protocol": "http",
        "host": "192.168.1.98",
        "port": "8080",
        "path": "",
        "username": "michto",
        "password": "frs76521",
        "ohversion": "v3",
        "token": "oh.nodered2024.QoJvbHq77YBqdc6nNqB7Da50U6pv9SomMq1aPrOamVYGiERTn9U6ozJuR9VjJtEOjVtmjCQZVoEWvliWcbDmqw"
    },
    {
        "id": "49e2d5c72b801c1b",
        "type": "iGlass-logic-variable-config",
        "name": "puissance",
        "description": "puissance"
    }
]
```
