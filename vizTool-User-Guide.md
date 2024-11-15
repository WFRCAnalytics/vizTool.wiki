# Introduction

The vizTool is designed to help users explore and understand travel demand model (TDM) results by providing visualizations of various transportation metrics through maps and charts. Users can examine different data dimensions to support decision-making and explore the input data used in TDM calculations. With insights into travel behavior across geographies and transportation modes, the vizTool facilitates comparisons of information related to roadways, transit ridership, mode splits, socioeconomic factors, and access to jobs and households.

# Accessing the vizTool

The vizTool can be accessed in two ways for WF-TDM v9.1:

- **Model Copy**: A version of the vizTool is included within the WF-TDM model package.
- **GitHub Repository**: Download the latest release from GitHub by following the release links.

The vizTool is also compatible with v9.0.x models with the help of a few scripts. To visualize older model data, please contact Bill Hereth for guidance.

# Demo Version

WFRC hosts an online version with sample data, available here: <a href="https://wfrc.org/viztool-beta-wftdm-v9.1.0/" target="blank">WFRC vizTool Beta v9.1.0</a>.

# Running vizTool via LocalHost

A localhost is a means of using your own computer as a web server. You can run a localhost for the vizTool in multiple ways. Here are two options:

1. Run the `_open.bat` file in the `Scenarios/.vizTool` subfolder. (Depending on networks security settings, sometimes this doesn't work)
2. Run `_start-server-static.py` with your own python environment


# Running vizTool on webserver

Copying the entire contents of the `Scenarios/.vizTool` subfolder will allow you to run it on your own webserver.

# Structure of App

![image](https://github.com/user-attachments/assets/402660a2-6b3d-4c80-a549-f7b7068430e6)

# Features of the App

![image](https://github.com/user-attachments/assets/e5168e65-54fc-4bb1-92e8-8e24044cb744)

# Scenario Selector

The values in the three select widgets in the Scenario Selector are as defined in your model control center

![image](https://github.com/user-attachments/assets/8ac02829-87f0-46c4-9d72-dc7ccc2f77d3)

![image](https://github.com/user-attachments/assets/0c91b858-104c-49e6-a359-3b59b09db205)


# Configuring the vizTool

In the `config` folder, there are some easily customizable variables in the `app.json`:

* **title**: title that is displayed in the top left of the vizTool
* **subtitle**: subtitle under title, which typically displays the version number
* **splash**: settings for splash dialog that first comes up
  * **title**: title of splash dialog
  * **textHtml**: html string of dialog content
  * **on**: set to `true` if you want to the dialog on and `false` if you want it off

For other settings, please visit the [Data Dictionary](https://github.com/WFRCAnalytics/vizTool/wiki/vizTool-Data-Dictionary)



