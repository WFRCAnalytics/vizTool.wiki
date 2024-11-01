# Getting Started

## Installing the vizTool

There are a few ways to use the vizTool with wf-tdm v9.1:

1. Use the copy including in the model
2. Download from GitHub repository. Follow the release links to get the latest.
3. Use WFRC's online versions. One of them with sample data is https://wfrc.org/viztool-beta-v910/

You can also use with v9.0.x models. If you want to visualize older model data in the new vizTool, please contact Bill Hereth for customized instructions.


## Configuring the vizTool

In the `config` folder, there are some easily customizable variables in the `app.json`:

* **title**: title that is displayed in the top left of the vizTool
* **subtitle**: subtitle under title, which typically displays the version number
* **splash**: settings for splash dialog that first comes up
  * **title**: title of splash dialog
  * **textHtml**: html string of dialog content
  * **on**: set to `true` if you want to the dialog on and `false` if you want it off

For other settings, please visit the [Data Dictionary](https://github.com/WFRCAnalytics/vizTool/wiki/vizTool-Data-Dictionary)


