# Servicemeldung UNREACH unterdrücken

Typischer Usecase: Ein Zwischenstecker für die Weihnachtsbaum-Beleuchtung ist 11 Monate im Jahr ausser Betrieb was eine
UNREACH Servicemeldung verursacht. Diese kann nicht bestätigt werden, es ist mit diesem Flow jedoch möglich der CCU-
Logikschicht vorzugaukeln dass das Gerät wieder erreichbar ist. Hierfür wird jedes mal wenn ein RPC Event UNREACH
empfangen wird ein Event erzeugt der die Servicemeldung entfernt und der ReGaHSS (Logikschicht) per RPC mitgeteilt wird.

[[img/unreach-flow.png]]

Als erstes wird ein Node vom Typ _RPC Event_ genutzt und so konfiguriert dass er nur Events ausgibt wenn der Datenpunkt
_UNREACH_ ist:

[[img/unreach-rpc-event.png]]

Ein Node vom Typ _function_ übernimmt das erzeugen des RPC Events - und zwar nur dann wenn `msg.payload` wahr ist und
`msg.channelName` im Array `channels` enthalten ist:

[[img/unreach-function.png]]

```javascript
const channels = [
    'Zwischenstecker Weihnachtsbaum:0'
];

if (msg.payload && channels.includes(msg.channelName)) {
    msg.payload = ['nr', msg.channel, 'UNREACH', false];
    return msg;    
}
```

Dieser Event wird dann mit einem Node vom Typ _RPC_ an die ReGaHSS (Logikschicht) gesendet:

[[img/unreach-rpc.png]]


[Flow JSON](flows/unreach.json)