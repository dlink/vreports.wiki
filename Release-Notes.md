V3.10.00 - 9/10/2026

- Columns: New type: link_select

V3.09.01 - 8/26/2026

- Reconfiguring gunicorn setup
- Report Base: prevent dup report titles when the report_title and base_table name are the same. Orders [orders] --> Orders
- Requirements: Flask bump
- Requirements: updated
- Rework for updated nginx, and gunicorn configs
- yaml updates

V3.09.00 - 6/22/2026

- Support for control type: tree and multi_tree menu rendering

V3.08.00 - 6/02/2026

- Bumps [werkzeug](https://github.com/pallets/werkzeug) from 3.0.6 to 3.1.5.
- Controls inits: fix for strings
- Controls inits: fix for datetime
- .gitignore: added tmp
- JS: show loading indicator when sort columns
- JS: Support get vs post form_method, as well as reset_page_num
- ReportBase: better handling of report_name, and base_table_name
- ReportBase: Support for expandParams in column link attributes
- report_short_desc: added some truncation
- Report SQL Builder: no_sum_trigger, and no_summ_multi_value_trigger changes
- Report SQL Builder: support for force_index
- Report SQL Builder: support for multi_value_triggers and no_summary_if
- Report SQL Builder: support for mysql8 no double quotes
- Reset page_num on submit
- show_summary_totals: now defaults off. turn on via URL in customize report
- Vreports.js: adding support for multi-select, and excel-like conditional formating

V3.07.00 - 9/11/2025

- Multiple Column Sort Support

V3.06.00 - 9/8/205

- Implementing multiple select menus
- Allow override Report Name with URL params
- Csv download: filename is now report_short_description
- Customize Report: added report title as header
- Report SQL Builder: support for no_summary_totals

V3.05.00 - 5/18/2025

- Show totals row on summaries
- Main.yaml: New initial setting param: show_totals
- Show Total css styling

v3.04.00 - 5/15/2025

- Customize Report: Added "Rows to Show" dropdown configurator
- Requirements version updates
- Bump Jinga2 to 3.16
- Bump gunicorn to 23.0.0, werkzeug to 3.0.6
- Bump PyMySQL to 1.1.1
- Bump Flask version requirement

v3.03.00 - 4/4/2025

- Column Sort: Default desc on numbers
- Percent Columns: change from 2 decimals to 1 decimal
- ReportBase: support for additional_conf_file. Required for multi-tenant multi-db support
- Reportbase: make all columns default to sort desc except type=string
- Support for giving columns unique html class attributes
- bug fix
- column types: Added dollars, and round_dollars
- default_images bug fis

v3.02.00 - 11/15/2024

- Report SqlBuilder: Support for new aggregate_func2 directive

v3.01.00 - 7/08/2020 .. 11/15/2024

- ReportBase:
  - Allow override of PARAMETER_FILES_DIR
  - Allow overriding of images names

  - Apply class=vpercent on percent columns
  - Display integer type fields with thousands comma
  - Remove toEntity() for csv

- ReportFilters:
  - Multiple elements allowed indicator simplified to just (s)
  - Deal with Nones in dropdown menus

- ReportSummaries
  - Sort dropdowns
  - Upped number of Summaries from 4 to 10

- ReportSqlBuilder:
  - Introduced mssql flag for limit clause

- General
  - genColumnsYaml: PY3 and mssql support
  - requirements: updated PyMySQL from 1.02 to 1.10

v3.00.00 - 7/07/2020

- Python 3 migration.

v2.02.01 - 2/28/2019

- Customize Reports: Added support for multiple summarize-by fields

v2.02.00 - 2/19/2018

- Added Left Navigation Menu, which Users can hide or show

- Added Generic BasePage for creating customer reports that do not use the auto generated SQL from Customize Reports

v2.01.00 - 1/26/2018

- Allow db parameters to come from VCONF config file.  PARAMETER_FILES_DIR can override but no longer neccessary

v2.00.02 - 1/24/2018

- Fixed Row Count in Report Description, when Joins bring in one-to-many tables.

v2.00.01 - 12/26/2017

- Refactored css and js to be more consolidated

v2.00.00 - 12/24/2017

- New Skin - cleaner more professional look
- Refactored ReportControls: ReportSummaries has been separated out

v1.4.4 - 03/10/2017

- ReportColumns: Added [Clear Columns] Button

v1.4.2 - 09/14/2016

- ReportSQLbuilder: Allow table_join requirs to go 4 levels deep

v1.4.1 - 07/27/2016

- ReportBase: Remove CGI traceback errors created on redirecto to nodata.py

v1.4.0 - 07/18/2016

- Main Yaml config: Support group_by parameter

v1.3.2 - 05/10/2016

- Close Customize Report bug fix

v1.3.1 - 04/22/2016

- Allow trackeback to disk, and to not display in browswer for production systems

v1.3.0 - 03/29/2016

- Add allow/disallow csv download support

v1.2.1 - 03/23/2016

- Add Column format documenation

v1.2.0 - 03/22/2016

- Control Filters: support multiple - space separated values

v1.1.0 - 01/20/2016

- Improved Customization UI
- Re-skinning Buttons

v1.0.2 - 01/19/2016

- ReportBase: configs support env. vars

v1.0.1 - 12/16/2015

- ReportBase: Support report_name as a parameter
- Style Changes: Control links changed to buttons

v1.0.0 - 10/28/2015

- Initial Release Notes Entry
- Started refactoring Code into reusable libraries in Jan 2013
- Initial code base started for single purpose report in 08/2010
