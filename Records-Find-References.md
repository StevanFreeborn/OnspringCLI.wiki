This command is intended to help [Onspring](https://onspring.com) customers locate all content records in their instance that reference a particular record in a particular app. This command will produce a report in the form of a `.csv` file that contains information about each reference.

## General Usage

When executing the command you will need to provide it with a `Source API Key`, an `App Id`, and a list of `Record Ids` for which you want to find references to.

These pieces of information need to be provided as command-line arguments.

```sh
onspringcli.exe records find references -sk 000000ffffff000000ffffff/00000000-ffff-0000-ffff-000000000000 -a 100 -r 1,2
```
**Notes:**

- `Source Api Key` can be obtained as outlined in this repository's README.md [API Key](https://github.com/StevanFreeborn/OnspringCLI#apikey) section.
- `App Id` can be obtained...
  - by using the [Onspring API's](https://api.onspring.com/swagger/index.html) /Apps endpoint
  - by looking at the URL of the app in your browser. i.e. `https://instance.onspring.com/Admin/App/134`
- `Record Ids` can be obtained
  - by using the by using the [Onspring API](https://api.onspring.com/swagger/index.html)
  - by looking at the URL of the record in your browser. i.e. `https://instance.onspring.com/Content/759/3`

## Options

This command currently has a number of options that can be passed as command-line arguments to alter the behavior of the command. These can be viewed by passing the `-h` or `--help` option to the command.

- **App Id:** `--app-id` or `-a`
  - Allows you to specify an App Id in which the records are located
  - **Example usage:** `onspringcli.exe records find references -a 100`
- **Record Ids:** `--record-ids` or `-r`
  - Allows you to specify which records you want to find references for
  - **Example usage:** `onspringcli.exe records find references -r 1,2,3`

**Note:**

- These are in addition to the [Global Options](https://github.com/StevanFreeborn/OnspringCLI#global-options) detailed in this repository's README.md.

## Output

## Report