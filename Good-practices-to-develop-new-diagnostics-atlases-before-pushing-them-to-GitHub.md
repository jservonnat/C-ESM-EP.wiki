In this page you will find the good practices to develop your own atlas pages before pushing them to GitHub.

After you cloned the C-ESM-EP code in your directories, and created a branch, follow these steps.

## 1. Create your own comparison to develop your atlas in dev_comparisons
```
# - Copy standard_comparison in dev_comparisons
cp -r standard_comparison dev_comparisons
# - Rename it with a name that will make sense in the context of sharing the code with everybody
# --> ex: JD_PISCES_comparison (for the development made by Julie Deshayes on PISCES atlases)
# --> !! avoid 'my_comparison' (or at least add your initials
cd dev_comparisons
mv standard_comparison JD_PISCES_comparison
```

## 2. Remove all the directories you don't need in your comparison

## 3. Develop your own atlas... and push it 



start by copying standard_comparison in dev_comparisons
Remove everything you don't need

Create 

Put all your modifications in params; not in cesmep_modules, not in the CliMAF code; we will insert your devs afterwards

- calias
- derive
- project
- custom_plot_params
- custom_obs_dict