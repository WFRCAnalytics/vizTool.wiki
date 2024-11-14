# Introduction

The vizTool is designed to help users explore and understand travel demand model (TDM) results by providing visualizations of various transportation metrics through maps and charts. Users can examine different data dimensions to support decision-making and explore the input data used in TDM calculations. With insights into travel behavior across geographies and transportation modes, the vizTool facilitates comparisons of information related to roadways, transit ridership, mode splits, socioeconomic factors, and access to jobs and households.

# Accessing the vizTool

The vizTool can be accessed in multiple ways for WF-TDM v9.1:

- **Online Version**: WFRC hosts an online version with sample data, available here: <a href="https://wfrc.org/viztool-beta-wftdm-v9.1.0/" target="_blank">WFRC vizTool Beta v9.1.0</a>.
- **Model Copy**: A version of the vizTool is included within the WF-TDM model package.
- **GitHub Repository**: Download the latest release from GitHub by following the release links.

The vizTool is also compatible with v9.0.x models with the help of a few scripts. To visualize older model data, please contact Bill Hereth for guidance.

# Configuring the vizTool

In the `config` folder, there are some easily customizable variables in the `app.json`:

* **title**: title that is displayed in the top left of the vizTool
* **subtitle**: subtitle under title, which typically displays the version number
* **splash**: settings for splash dialog that first comes up
  * **title**: title of splash dialog
  * **textHtml**: html string of dialog content
  * **on**: set to `true` if you want to the dialog on and `false` if you want it off

For other settings, please visit the [Data Dictionary](https://github.com/WFRCAnalytics/vizTool/wiki/vizTool-Data-Dictionary)


