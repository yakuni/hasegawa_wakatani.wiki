# Getting started
Install [Jax](https://github.com/google/jax) with GPU if needed. You might want to create a virtual environment with [venv](https://docs.python.org/3/library/venv.html) for example.
```bash
git clone https://github.com/Yakumoo/hasegawa_wakatani
cd hasegawa_wakatani && mkdir workspace
pip install -e .
```

# Define your model
We create a `.yaml` file to define the model we want to use and its parameters. For example:
```shell
mkdir -p workspace/pspectral_2d && touch workspace/pspectral_2d/psectral_2d.yaml
```
Edit this file and choose the model and the parameters. For example:
```yaml
hasegawa_wakatani_pspectral_2d:
  grid_size: 682
  tf: 100
```

# Run the simulation
```shell
python -m hasegawa_wakatani workspace/pspectral_2d/psectral_2d.yaml
```
It will save the data simulation into `workspace/pspectral_2d/psectral_2d.zarr` and produce some plots in the same folder. If you want to handle the data on your own, you can open it using [Xarray](https://docs.xarray.dev):
```python
import xarray as xr

with xr.open_dataarray("workspace/pspectral_2d/psectral_2d.zarr", engine="zarr") as da:
    pass
print(f"{da.dims}\n{da.coords}\n{da.attrs}")
```
Usually, the dimensions are `time, x, y if 2d, fields` and `da.attrs` contains all the parameters of the model and other informations.

# To resume a simulation
Increase `tf` int the `.yaml` file and use the same command as above or use (change the value as you like)
```shell
python -m hasegawa_wakatani workspace/pspectral_2d/psectral_2d.zarr --tf 1000
```
If you just want to start a new longer simulation from the beginning, delete the `.zarr` file first: `rm -rf workspace/pspectral_2d/psectral_2d.zarr`.

# To plot from an existing `.zarr` file
```bash
python -m hasegawa_wakatani workspace/pspectral_2d/psectral_2d.zarr
```
It will recognize the model and plot accordingly.

# To run a command
A command is a script. You can find them in [`commands.py`](https://github.com/Yakumoo/hasegawa_wakatani/blob/main/hasegawa_wakatani/commands.py). For example:
```python
python -m hasegawa_wakatani compare_1d
```