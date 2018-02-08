On this page you will find the basic steps to run the C-ESM-EP on Ciclad or Curie for the first time.

### Get the C-ESM-EP
Start by cloning the sources on your /home:
On Ciclad:
```
git clone https://github.com/jservonnat/C-ESM-EP.git
```
On Curie:
```
git clone jservon@ciclad.ipsl.jussieu.fr:~/C-ESM-EP/git C-ESM-EP
```

Then run the standard_comparison comparison (provided as an example):
```
python run_C-ESM-EP.py standard_comparison
```
This will submit one job per available component/atlas in the standard_comparison directory.

The script will return the url of the C-ESM-EP html frontpage:

Note: if you just want to get the url of a comparison without running the atlases, add url at the end of the command line and the script will simply return the url of the frontpage:
```
python run_C-ESM-EP.py standard_comparison url
```
