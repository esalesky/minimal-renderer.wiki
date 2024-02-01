On a mac, you need to configure pangocairo to use fontconfig as opposed to alternatives available on mac.  
Then, ensure only the intended font(s) are used (and not others installed on the system).

Setting this up involves 4 steps:
1. Install fontconfig if not installed  
2. Whitelist fonts to be used in a config file  
3. Blacklist other fonts to control fallback font set
4. Import for use in python

## 1. Fontconfig
Fontconfig should likely be installed already. If not, I recommend installing it with homebrew:
```bash
brew install fontconfig
```  
Homebrew may place the default system conf file `fonts.conf` in one of the following paths, depending on your version:
```bash
/opt/homebrew/etc/fonts/
/usr/local/homebrew/etc/fonts/
/usr/local/etc/fonts/
```
Run `which brew` to see where homebrew is installed.

## 2. Whitelisting fonts
First, create a font configuration file for this project:
```bash
cd /opt/homebrew/etc/fonts
cp fonts.conf visrep.conf
```
Add the directory with the default font as well as the fallback fonts directory in the `<!-- Font directory list -->` section at the top of the config file, like so:  
`  <dir>[full path to this repository]/fairseq/data/visual/fonts</dir>`

## 3. Blacklisting fonts
To blacklist fonts (i.e. ensure that system fonts which are not in your fallback fonts directory are not used as fallbacks) you need to comment the default lines (ex: `<dir>/System/Library/Fonts</dir>` , ...).  

## 4. Use in Python
In the renderer file or notebook environment being used, add the following two lines to ensure pangocairo uses the fontconfig backend and yoru new conf file:
```
os.environ["PANGOCAIRO_BACKEND"] = "fontconfig"
os.environ["FONTCONFIG_FILE"] = "/usr/local/etc/fonts/visrep.conf"
```
These options are specified in [`fairseq/data/visual/image_generator.py`](https://github.com/esalesky/visrep/blob/multi/fairseq/data/visual/image_generator.py#L39) with the default `abc.conf` file for linux, but MacOS overrides these settings. 

You should now be good to go! To make sure, verify your configuration below.



# ✅ Configuration verification
We have included a Jupyter notebook to walk through expected renderer outputs and help debug potential issues.  
Check it out here: [renderer demonstration notebook](https://github.com/esalesky/visrep/blob/multi/renderer-demonstration.ipynb).

You will know your setup is successful if there is no fontconfig error message when loading a ttf file for a font that is not installed on your system.  
A simple way to test fallback fonts is to render a sentence with text which requires two Noto fonts.  
If when previewing the rendering output you both do not observe squares for unknown glyphs and both scripts are in the intended font (e.g. do not use Arial or another default system font with high coverage) then fallback fonts are enabled and restricted to the intended set.

Example: `sentence = 'test ख़ ज़ीरा आस्ट्रेलिया के पाल हेनली के साथ जोड़ी उल्लू शुरू test'`  
- Without fallback options, there will be white rectangles in place of uncovered characters.  
- With system fonts not blacklisted, characters requiring fallback may appear in Arial or a font other than the Noto fonts in the [`fallback_fonts`](https://github.com/esalesky/visrep/tree/multi/fairseq/data/visual/fonts/fallback_fonts) directory.  
- With the correct Noto fallback fonts loaded, covered characters will appear in the specified mono font, and the others will appear in standard Noto. 
