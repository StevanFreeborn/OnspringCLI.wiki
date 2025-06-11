This command is intended to help Onspring customers to roll backward or forward the value in a set of list and/or date fields in one or more apps by a specific number of years.

## General Usage

When executing the command you will need to provide it with a `Source API Key`, the `Years` by which you want to modify the value, and the `File` that provides the list of fields you want to update.

These pieces of information need to be provided as command line arguments.

```pwsh
onspringcli.exe records update bulk year --file C:\Path\to\file.csv --years 1 --source-api-key 000000ffffff000000ffffff/00000000-ffff-0000-ffff-000000000000
```
**Notes:**

- `Source Api Key` can be obtained as outlined in this repository's README.md [API Key](https://github.com/StevanFreeborn/OnspringCLI#apikey) section.

### Example File

The file you provide to this command needs to be a `.csv` file that contains two columns which identify the app in which a field resides and the name of that field. Below is an example:

```txt
App,Field
Risk Engagements,Fiscal Year
```

**Note:** This file must have header columns as show above. For the app the header value can be `App`, `AppName`, or `App Name`. For the field the header value can be `Field`, `FieldName`, or `Field Name`.

## Options

This command currently has a number of options that can be passed as command-line arguments to alter the behavior of the command. These can be viewed by passing the `-h` or `--help` option to the command.

- **File:** `--file` or `-f`
  - Allows you to specify a list of date and/or list fields in one or more app to update.
  - **Example usage:** `onspringcli.exe records update bulk year -f C:\Path\to\file.csv`
- **Years:** `--years` or `-y`
  - Allows you to specify how many years you want to move the existing value in a field forward or backward.
  - **Example usage:** `onspringcli.exe records update bulk year -y 1`

**Note:** These are in addition to the [Global Options](https://github.com/StevanFreeborn/OnspringCLI#global-options) detailed in this repository's README.md.

## Troubleshooting

### Permissions

It is possible that you might encounter a situation where the app starts and passes the validation step, but then encounters an issue updating records. You'll want to make sure that the API key you are using has all the necessary permissions to read and edit the fields and apps in question. See the [Permissions Considerations](https://github.com/StevanFreeborn/OnspringCLI?tab=readme-ov-file#permission-considerations) section in this Repository's `README.md` for reference.

### Workflow

If this app attempts to update records that are actively enrolled into workflow it is possible that while the app can read these records, it will be unable to update them. You may see an output in the logs similar to the following when this occurs:

```pwsh
[16:37:55 INF] Starting bulk year update
[16:37:55 INF] Loading settings from C:\Path\to\file.csv.
[16:37:55 INF] Validating apps.
[16:37:56 INF] Validating fields.
[16:37:56 INF] Updating records...
[16:37:56 INF] Records retrieved from app 549 for page 1 of 1.
[16:37:56 INF] Record 3 in Risk Engagements updated successfully
[16:37:56 INF] Record 4 in Risk Engagements updated successfully
[16:37:57 ERR] Unable to save record. NotFound - No existing record could be found..
[16:37:57 WRN] Unable to update record 5 in Risk Engagements
[16:37:57 INF] Record 6 in Risk Engagements updated successfully
[16:37:57 ERR] Unable to save record. NotFound - No existing record could be found..
[16:37:57 WRN] Unable to update record 7 in Risk Engagements
[16:37:57 ERR] Unable to save record. NotFound - No existing record could be found..
[16:37:57 WRN] Unable to update record 8 in Risk Engagements
[16:37:57 INF] Record 9 in Risk Engagements updated successfully
[16:37:57 INF] Updated 4 record(s) in app Risk Engagements.
[16:37:57 INF] Finished bulk year update
```

In this case you will likely want to disable workflow for the app(s) in question prior to running this tool and then re-enabling workflow after.