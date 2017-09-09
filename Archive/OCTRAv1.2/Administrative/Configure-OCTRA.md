##Configure OCTRA
You can change OCTRA's application preferences easily by changing ist appconfig.json file. You can find this file in the "config" folder. If you are using an older version of OCTRA please make sure to update your appconfig.json to the new structure after upgrading the other files.

Here is an example what the appconfig looks like:
````
    {
      "version": "1.1.0",
      "audio_server": {
        "url": ""
      },
      "octra": {
        "login": {
          "enabled": true
        },
        "showdetails": true,
        "responsive": {
          "enabled": true,
          "fixedwidth": 1200
        },
        "allowed_browsers": [
        ],
        "languages":["de", "en"]
      }
    }
 ````
 
###Description of the preferences:

- version:
  The versions shows which version of OCTRA is compatible with this configuration.

- audio_server.url:
  Set the server that offers the audiofiles and a database compatible with OCTRA.
 
- octra.login.enabled:
  Set enabled to true if you want enable the online mode.
  
- showdetails:
  This option is set if you want to show the "Show details" link on the bottom left corner. When you click on this link a view of details pops out. This view shows you if events are logged correctly etc.

- responsive.enabled:
  If this is set OCTRA adjust its view relative to the windows width. OCTRA can than be used by mobile Browsers.
  
- responsive.fixedwidth:
  If responsive.enabled is false the view's width will be fixed to this value.
  
- allowed_browsers:
  You can define the names of browsers which can be used. Because OCTRA was tested in Chrome it's recommended to use Chrome.
  
- languages:
  If you translated OCTRA to other languages, you can define these in this array. For each language there has to be one octra_<lang>.json in /assets/iln8/octra