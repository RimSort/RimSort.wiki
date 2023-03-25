Content to be added

## Running RimSort

### Downloading a Release

### Running the Executable

#### Windows
* Open `RimSort.exe`!

#### MacOS
* Open `RimSort.app`!
* Mac users should keep in mind that Apple has it's own Runtime Protection called [Gatekeeper](https://support.apple.com/guide/security/gatekeeper-and-runtime-protection-sec5599b66df/web)
    * This can cause issues when trying to run RimSort (or execute dependent libs)!
    * You can circumvent this issue by using `xattr` command to manually whitelist:
        * `xattr -d com.apple.quarantine RimSort.app`
        * `xattr -d com.apple.quarantine libsteam_api.dylib`

#### Linux
* Run `./RimSort`

### Alternatives

## Using RimSort

### Game Configuration Panel

### Mod Lists

### Actions Bar

### Mod Info Panel

### Obtaining your Steam API key & using it with RimSort Dynamic Query


1. Open Steam's[ API Key signup page.](https://steamcommunity.com/login/home/?goto=%2Fdev%2Fapikey) It requires a Steam account and a domain name to register it to, but I've found the actual domain you use does not seem to matter:

![image](https://user-images.githubusercontent.com/2766946/223573964-ace0a4e6-872a-4b50-b37c-902f14469c43.png)


2. Here is what you should see after signing up for a Steam account and registering for a new API key:

![image](https://user-images.githubusercontent.com/2766946/223573999-5f15abc6-c9e4-43c3-955a-95f2b9523fa2.png)


3. _**Keep your new Steam key private and do not share with anyone.**_ After clicking the Register button, you will be shown your new Steam API key. To obtain a new Steam API key, it is as easy as clicking the Revoke button and then registering a new key.


4. You can add this to RimSort by right-clicking the "Refresh" button:

[adding a key](https://user-images.githubusercontent.com/2766946/223575401-4484c7fb-9419-4dd9-8a00-3819c4bef965.webm)


5. If you have RimSort Dynamic Query set as your external metadata source, the query will NOT run and unless you already have a database that is cached. You can find check for a cached database in `data/db_json_data.json`. RimSort will store your API key in plain text in your RimSort `settings.json` - make sure that you have appropriate permissions on this file. Here is how you can change your "External Metadata Source" to RimSort Dynamic Query in Settings:

![image](https://user-images.githubusercontent.com/2766946/223577138-fbd113e7-94ba-408e-b139-8a7dd878cc4a.png)

6. Click "Refresh" if you haven't already. This will refresh the metadata as if you started RimSort again.