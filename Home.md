Ein speziell für die Daten der TMB zugeschnittener Converter, der die Daten an die [JSON to GraphQL API](https://github.com/ikuseiGmbH/smart-village-app-converter-json2graphql/wiki) sendet.

per CronJob werden XML-Daten in regelmäßigen Abständen geladen und in ein JSON übersetzt. Anschließend werden die Daten über den JSON2GraphQL Converter an den MainServer übermittelt.