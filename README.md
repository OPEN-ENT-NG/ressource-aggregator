# ressource-aggregator (Mediacentre v2)

# À propos de l'application ressource-aggregator (Mediacentre v2)
* Licence : [AGPL v3](http://www.gnu.org/licenses/agpl.txt) - Copyright Régions Ile De France et Nouvelle Aquitaine, Département de Seine et Marne et ville de Paris
* Développeur : CGI / Edifice
* Financeurs : Régions Ile De France et Nouvelle Aquitaine, Département de Seine et Marne et ville de Paris
* Description : Module permettant d'accéder à la liste et de rechercher des ressources GAR, PMB et Moodle accessibles à l'utilisateur

# Présentation du module

L'application **ressource-aggregator (Mediacentre v2)** devrait permettre l'accès à/la recherche dans toutes les ressources disponibles pour l’utilisateur, à savoir :
 - Les ressources externes qui ne demandent pas d’authentification ;
 - Les connecteurs type Single Sign On ;
 - Les ressources via fédération d’identité ;
 - Le connecteur vers PMB (ou autres logiciels SIGB) pour les ressources physiques du CDI ;
 - Les ressources produites sur l’ENT (Moodle et autres contenus types « Exercices et évaluation », etc.) ;
 - Les ressources du GAR.

## Configuration
<pre>
{
  "name": "fr.openent~mediacentre~${mediacentreVersion}",
  "config": {
    "main" : "fr.openent.mediacentre.Mediacentre",
    "port" : 8064,
    "app-name" : "Mediacentre",
    "app-address" : "/mediacentre",
    "app-icon" : "${host}/mediacentre/public/img/logo-mediacentre.svg",
    "host": "${host}",
    "ssl" : $ssl,
    "sql" : true,
    "db-schema" : "mediacentre",
    "mediacentreUpdateFrequency": ${mediacentreUpdateFrequency},
    "auto-redeploy": false,
    "userbook-host": "${host}",
    "integration-mode" : "HTTP",
    "app-registry.port" : 8012,
    "mode" : "${mode}",
    "entcore.port" : 8009,
    "sources": {
        "fr.openent.mediacentre.source.GAR": true,
        "fr.openent.mediacentre.source.Moodle": true,
        "fr.openent.mediacentre.source.PMB": true,
        "fr.openent.mediacentre.source.Signet": true
    },
    "whitelist-sources": [],
    "textbook_typology": [
        "MAN"
    ],
    "wsPort": 3000,
    "highlightsPins": ${mediacentreHighlightsPins},
    "textHighlightsPins": "${mediacentreTextHighlightsPins}",
    "elasticsearch": true,
    "elasticsearchConfig" : {
        "server-uri": "${elasticServerURI}",
        "index": "${elasticIndexName}",
        "elasticsearch-ssl": ${elasticSearchSsl},
        "username": "${elasticSearchUsername}",
        "password": "${elasticSearchPassword}"
    }
  }
}
</pre>

Dans votre springboard, vous devez inclure des variables d'environnement :

<pre>
mediacentreUpdateFrequency = ${Integer}
mediacentreHighlightsPins = ${Boolean}
mediacentreTextHighlightsPins = ${String}
elasticServerURI = ${String}
elasticIndexName = ${String}
elasticSearchSsl = ${Boolean}
elasticSearchUsername = ${String}
elasticSearchPassword = ${String}
</pre>

**mediacentreUpdateFrequency** : Refresh frequency passed to the view, in ms (`mediacentreUpdateFrequency`, default 60000)
**mediacentreHighlightsPins** : Pinned resources at top structures are highlighted with a label (`highlightsPins`)
**mediacentreTextHighlightsPins** : Text displayed on highlighted pinned resources (`textHighlightsPins`)

`whitelist-sources` (list of domains of resources who need a redirection for mobile use) is set directly in the template (`[]` by default).

**elasticServerURI** : URI of Elastic Search server
**elasticIndexName** : End of the URI to point towards the right index (ex : '/mediacentre')
**elasticSearchSsl** : Is the Elastic Search server using SSL ?
**elasticSearchUsername** : Username to access Elastic Search server if there is Basic Authentication protection (else, left empty)
**elasticSearchPassword** : Password to access Elastic Search server if there is Basic Authentication protection (else, left empty)

