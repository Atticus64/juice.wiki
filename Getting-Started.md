_Juice is build with deno 🦕_

## Configuration

1. **Download the binary of juice in [releases page](https://github.com/Atticus64/juice/releases) or clone juice repository**
 * Or you can just installing with deno
```bash
deno install --allow-read --allow-env --allow-write --import-map=https://denopkg.com/Atticus64/juice@master/import_map.json -n juice --no-check https://denopkg.com/Atticus64/juice@master/src/main.ts
```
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




