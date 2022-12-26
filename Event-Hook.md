## Execution Flow

1. Black Box: Event Name
2. Red Line: Program Execution

![image](https://user-images.githubusercontent.com/44163945/209535317-db8fd016-6caa-4811-880f-6637d6e35b80.png)

## Commandline Example

### 1. Change extension to *.cbz after download complete

1. Check 'Download To Archive File (*.zip)' in 'Download'
2. Select 'Download Complete' in 'Event Hook'
3. Enter `'rename "${Download.Path}" "${Download.ArchiveName2}.cbz"'` to 'Commandline to execute'
4. Save and try

![image](https://user-images.githubusercontent.com/44163945/209537654-423ccf2c-19e3-4c28-9346-48e125faec3b.png)
