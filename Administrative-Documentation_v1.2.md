## Configuration
To make OCTRA configurable it uses different JSON files:

* [./config/appconfig.json](https://github.com/IPS-LMU/octra/wiki/OCTRA-app-configuration_v1-2): General options for OCTRA (e.g. setting languages, enabling online mode).
* ./config/localmode/projectconfig.json: Settings for the local mode. In the future for each project a projectconfig.json is needed.
* ./config/localmode/guidelines/: Definition of guidelines used for transcription.
* ./config/localmode/functions.js: Methods for validation and clean up the transcription text
* ./i18n/: Folder that contains translation files (JSON files)