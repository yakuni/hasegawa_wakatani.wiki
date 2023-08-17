Commands are useful scripts. You can find them in [`commands.py`](github.com/Yakumoo/hasegawa_wakatani/blob/main/hasegawa_wakatani/commands.py)

# `compare_1d`
It runs `hasegawa_wakatani_pspectral_1d` and `hasegawa_wakatani_findiff_1d` with the same parameters. It outputs the data simulation `workspace/compare_1d/compare_1d.zarr` and some plots for comparison.
![compare_1d_pcolor](https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/3878c50c-8959-40ab-bfcc-526d041361bb)
![compare_1d_profiles](https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/d45d567f-e00d-4f2c-a015-5d4451b25bb4)
As expected, we find similar results. As the time goes, the difference is notable.

# `compare_1d_params`
It runs `compare_1d` with different values of `C` and `κ`
![compare_1d_params_pcolor](https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/e2d61a9e-a1a2-4f9f-825a-8726a74c2581)
