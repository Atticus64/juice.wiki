_Juice is build with deno 🦕_

## Configuration

1. download the binary of juice in releases page or clone juice repository
2. Create juice.json config file in the same directory of juice binary or in $HOME/config/ dir
3. Paste the path of settings.json file of Windows Terminal in the config key of juice.json
 * like this:
```json
{
  "config": "C:\\path\\to\\settings.json"
}

```
4. Execute juice and especify terminal param

```
$ juice -t 'Windows Powershell' -s 'One Half Dark' 
```

### Note

The `--terminal` param is the name of the profile you want to change config




