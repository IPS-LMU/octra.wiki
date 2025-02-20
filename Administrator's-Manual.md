> [!IMPORTANT]
> ### This Wiki is outdated and is going to be re-structured
> In the future you will find here information for developers only. Information for project administrators can be found in the manual soon.

## Configuration files
To make OCTRA configurable it uses different JSON files:

* [./config/appconfig.json](OCTRA-app-configuration): General options for OCTRA (e.g. setting languages, enabling online mode).
* [./i18n/](Translation): Folder that contains translation files (JSON files)

The other JSON files can be changed by a project leader or an administrator. In version 1.2 OCTRA uses just one projectconfig.json file for each online and local mode. That means that if you want to use different configurations for different projects you need to install OCTRA on different domains. Later OCTRA will have one for each project used in OCTRA.

* [./config/localmode/projectconfig.json](Project-configuration): Settings for the local mode. In the future for each project a projectconfig.json is needed.
* [./config/localmode/guidelines/](Guidelines): Definition of guidelines used for transcription.
* [./config/localmode/functions.js](Functions-file): Methods for validation and clean up the transcription text