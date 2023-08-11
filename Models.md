# `hasegawa_mima_pspectral_2d `
Pseudo-spectral method of the Hasegawa-Mima model.
The equation is expressed in the Fourier space.
$$\frac{\partial \phi_k}{\partial t} = - \frac{[φ, φ - \Delta φ]_k + ik_yκφ_k}{1+k^2} - ν k^2 + \mathrm{forcing} \qquad \qquad νk^2 = ν_z \quad \text{if} \quad k_y=0 $$
Where the forcing term is a gaussian entered in `kx=0` and `ky=force_ky` with an amplitude `force_amplitude` and a random phase at each step.
```yaml
hasegawa_mima_pspectral_2D:
  grid_size: 682
  ν: 1.0e-4
  force_ky: 1
  force_amplitude: 5.0e-3
  atol: 1.0e-10
  rtol: 1.0e-6
  tf: 500
```
https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/9912cc2e-ece5-400e-ae6a-852d6054890f



# `hasegawa_wakatani_pspectral_2d`
Pseudo-spectral method (periodic boundaries).
These equations are expressed in the Fourier space.
$$\frac{\partial \phi_k}{\partial t} = - \frac{C_k}{k^2} (\phi_k -n_k) - ν_k\phi_k + \frac{1}{k^2} [\phi, \Delta{\phi}]_k \qquad \frac{\partial n_k}{\partial t} = C_k (\phi_k -n_k) - i \kappa k_y \phi_k -D_kn_k - [\phi,n]_k$$
where
$$[\phi, \Delta{\phi}]_k = \mathrm{RFFT2}\left(\mathrm{iRFFT2}(ik_xφ_k)\ \mathrm{iRFFT2}(-ik_yk^2φ_k) - \mathrm{iRFFT2}(ik_yφ_k)\ \mathrm{iRFFT2}(-ik_xk^2φ_k) \right)$$
 \ | Ck | νk | Dk
---|---|---|---
ky≠0 | C | νx * kx^2 + νy * ky^2 | Dx * kx^2 + Dy * ky^2
ky=0 (zonal flows) | 0 | νz | Dz
```yaml
hasegawa_wakatani_pspectral_2D:
  grid_size: 682
  domain: 50
  atol: 1.0e-10
  rtol: 1.0e-6
  νx: 1.0e-4
  νy: 1.0e-4
  νz: 1.0e-5
  Dx: 1.0e-4
  Dx: 1.0e-4
  Dz: 1.0e-5
  tf: 500
  video_length: 10
```
https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/dfd353bb-03be-4cfd-a015-f0cbbfbf9cbd

# `hasegawa_wakatani_findiff_1d`
$$\frac{\partial \Omega_k}{\partial t} = ik_y \left(\phi_k\frac{\partial \overline{\Omega}}{\partial x} - \Omega_k \frac{\partial \overline{\phi}}{\partial x} \right) + C\left(\phi_k - n_k\right) + ν_x \frac{\partial ^2\Omega_k}{\partial x^2} - ν_y k^2 \Omega_k$$

$$\frac{\partial n_k}{\partial t} = ik_y \left( \left(\frac{\partial \overline{n}}{\partial x} - \kappa\right)\phi_k - \Omega_k \frac{\partial \overline{\phi}}{\partial x}\right) + C\left(\phi_k - n_k\right) + D_x \frac{\partial ^2n_k}{\partial x^2} - D_y k^2 n_k$$

$$\frac{\partial \overline{\Omega}}{\partial t} = 2 k_y \frac{\partial }{\partial x} \mathrm{Im}\{\phi_k^* \Omega_k\} - \nu_z\overline{\Omega} \qquad \frac{\partial \overline{n}}{\partial t} = 2 k_y \frac{\partial }{\partial x} \mathrm{Im}\{\phi_k^* n_k\} + D_z\overline{n}$$
