All the equations are dimensionless.

Nomenclature:
- n : density
- φ : electric potential
- Ω = Δφ : vorticity
- κ : density gradient
- C : adiabatic parameter
- ν : viscosity
- D : diffusivity
- Xₖ : X in the Fourier space
- X̅ = 1/Ly ∫_y X(x,y) dy : zonal average
- X̃ = X - X̅ : fluctuations
- [X,Y] = ∂ˣX∂ʸY - ∂ʸX∂ˣY : [Poisson bracket](https://en.wikipedia.org/wiki/Poisson_bracket)
- X* : conjugate of X


# `hasegawa_wakatani_pspectral_2d`
Pseudo-spectral method (periodic boundaries) of the Hasekawa-Wakatani model in 2D.

We used the 2/3 rule for the zero padding to avoid aliasing effects. These equations are expressed in the Fourier space.
$$\frac{\partial \phi_k}{\partial t} = - \frac{C_k}{k^2} (\phi_k -n_k) - ν_k\phi_k + \frac{1}{k^2} [\phi, \Delta{\phi}]_k \qquad \frac{\partial n_k}{\partial t} = C_k (\phi_k -n_k) - i \kappa k_y \phi_k -D_kn_k - [\phi,n]_k$$
where
$$[\phi, \Delta{\phi}]_k = \mathrm{RFFT2}\left(\mathrm{iRFFT2}(ik_xφ_k)\ \mathrm{iRFFT2}(-ik_yk^2φ_k) - \mathrm{iRFFT2}(ik_yφ_k)\ \mathrm{iRFFT2}(-ik_xk^2φ_k) \right)$$
 \ | $C_k$ | $ν_k$ | $D_k$
---|---|---|---
$k_y≠0$ | $C$ | $ν_x * k_x^2 + ν_y * k_y^2$ | $D_x * k_x^2 + D_y * k_y^2$
$k_y=0$ (zonal flows) | $0$ | $ν_z$ | $D_z$

The initial state is initialised in the Fourier space.

```yaml
hasegawa_wakatani_pspectral_2d:
  grid_size: 682
  domain: 50
  atol: 1.0e-10
  rtol: 1.0e-10
  νx: 1.0e-4
  νy: 1.0e-4
  νz: 1.0e-5
  Dx: 1.0e-4
  Dx: 1.0e-4
  Dz: 1.0e-5
  tf: 500
  video_length: 10
```
https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/fc988d5d-d355-4c9b-a5fc-273325de48cd

Runtime (GPU RTX 3060) ≈ 1h20

# `hasegawa_wakatani_pspectral_1d`
Pseudo-spectral method of the single poloidal mode of Hasekawa-Wakatani.

It is simply a wrapper of `hasegawa_wakatani_pspectral_2d` where the `grid_size` in the y direction is 4. The domain in the y direction is `2*pi/ky` where `ky` is the most unstable wave number (maximizing the growth rate γ) computed numerically. See also [`hasegawa_wakatani_findiff_1d`](https://github.com/Yakumoo/hasegawa_wakatani/wiki/Models#hasegawa_wakatani_findiff_1d).
```yaml
hasegawa_wakatani_pspectral_1d:
  grid_size: 682
  domain: 50
  νx: 1.0e-2
  νy: 1.0e-4
  νz: 1.0e-5
  Dx: 1.0e-4
  Dy: 1.0e-4
  Dz: 1.0e-5
  tf: 300
  atol: 1.0e-10
  rtol: 1.0e-10
  video_length: 30
  video_fps: 100
```
We increased νx because the loss of νy/modes in the y direction

![pspectral_1d_decomposed](https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/88dd9a11-9f95-494f-aa18-d6d70b777a19)




# `hasegawa_wakatani_findiff_1d`
Finite difference method of the single poloidal mode model.

In this model, only one poloidal mode is kept. Therefore, we can express n, φ and Ω this way:
$$X = \overline{X} + X_k e^{ik_yy} + X_k^* e^{-ik_yy}$$
where `ky` is a parameter, the single poloidal mode, the most unstable wave number. The equations become:
$$\frac{\partial \Omega_k}{\partial t} = ik_y \left(\phi_k\frac{\partial \overline{\Omega}}{\partial x} - \Omega_k \frac{\partial \overline{\phi}}{\partial x} \right) + C\left(\phi_k - n_k\right) + ν_x \frac{\partial ^2\Omega_k}{\partial x^2} - ν_y k_y^2 \Omega_k$$

$$\frac{\partial n_k}{\partial t} = ik_y \left( \left(\frac{\partial \overline{n}}{\partial x} - \kappa\right)\phi_k - \Omega_k \frac{\partial \overline{\phi}}{\partial x}\right) + C\left(\phi_k - n_k\right) + D_x \frac{\partial ^2n_k}{\partial x^2} - D_y k_y^2 n_k$$

$$\frac{\partial \overline{\Omega}}{\partial t} = 2 k_y \frac{\partial }{\partial x} \mathrm{Im}\{\phi_k^* \Omega_k\} - \nu_z\overline{\Omega} \qquad \frac{\partial \overline{n}}{\partial t} = 2 k_y \frac{\partial }{\partial x} \mathrm{Im}\{\phi_k^* n_k\} - D_z\overline{n}$$

where

$$\overline{\Omega} = \left(\frac{\partial^2}{\partial x^2} - k_y^2\right ) \overline{\phi} \qquad \Omega_k = \frac{\partial^2}{\partial x^2} \phi_k$$

and (from the dispersion relation, [see](https://arxiv.org/abs/2202.09593))

$$
\begin{align*}
    k_{y} &= \underset{k_y}{\mathrm{argmax}}\ γ(\mathbf{k})|_{k_x=0} & γ(\mathbf{k}) &= -A + \sqrt{\frac{H+G}{2}} \\
    H&=\sqrt{G²+\left(Cκ\frac{k_y}{k²}\right)²} & A &= \frac{1}{2} \left(Dk²+C + \left(\frac{C}{k²} + νk²\right)\right)\\
    G&=B²+\left(\frac{C}{k}\right)² & B &= \frac{1}{2} \left(Dk²+C - \left(\frac{C}{k²} + νk²\right)\right)
\end{align*}
$$

```yaml
hasegawa_wakatani_findiff_1d:
  grid_size: 682
  domain: 50
  νx: 1.0e-2
  νy: 1.0e-4
  νz: 1.0e-5
  Dx: 1.0e-4
  Dy: 1.0e-4
  Dz: 1.0e-5
  acc: 10
  tf: 300
  atol: 1.0e-10
  rtol: 1.0e-10
  video_length: 30
  video_fps: 100
```

## Periodic
Note the result is similar to [`hasegawa_wakatani_pspectral_1d`](https://github.com/Yakumoo/hasegawa_wakatani/wiki/Models#hasegawa_wakatani_pspectral_1d) because it is the same problem solved with 2 different methods.
![findiff_1d](https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/420e133f-7e0c-4827-813c-db04e0e60909)

## Dirichlet
We simply add this line as a parameter in the `.yaml` file:
```yaml
  boundary: dirichlet
```
![findiff_1d_dirichlet](https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/a679af0b-f09b-45d9-905a-f8752e5e6bcb)

## Force
The goal is to create a natural density gradient.
In this configuration:
- we set `κ=0`
- we add a source term S in the equation of n̅ wich represents the particle injection from the center. Its distribution a gaussian centered on the left hand side of the domain. We also add a small well on the right hand side to act like the loss of the particle at the edges. The equation becomes:
$$\frac{\partial \overline{n}}{\partial t} = 2 k_y \frac{\partial }{\partial x} \mathrm{Im}\{\phi_k^* n_k\} - (D_z + \mathrm{well})\overline{n} + S$$
- the boundary conditions are:

side | n̅, Ω̅ | nₖ, Ωₖ
---|---|---
left | `neumann` | `dirichlet`
right | `dirichlet` | `dirichlet`

```yaml
  κ: 0
  ky: 1.3
  tf: 2000000
  boundary: force 0.001
```
where `0.001` is the amplitude of the source term and we increased the simulation time `tf`.

![force](https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/fe254cdf-2a74-4bf4-acdf-29b0f579672b)



# `hasegawa_wakatani_findiff_2d`
Finite difference method of the Hasegawa-Wakatani model in 2D (centered grid).

This is much slower than [`hasegawa_wakatani_pspectral_2d`](https://github.com/Yakumoo/hasegawa_wakatani/wiki/Models#hasegawa_wakatani_pspectral_2d)

$$\frac{\partial\Delta \phi}{\partial t} = -[\phi, \Delta \phi] + C (\tilde{\phi} - \tilde n) + \nu\Delta^2 \tilde{\phi} - \nu_z\Delta \overline{\phi} \qquad \frac{\partial n}{\partial t} = -[\phi, n] + C (\tilde{\phi} - \tilde n) + D\Delta \tilde{n} - D_z \overline{n} - \kappa \frac{\partial\phi}{\partial y}$$

We compute φ by solving Ω=Δφ at each time step.

```yaml
hasegawa_wakatani_findiff_2d:
  grid_size: 800
  domain: 50
  D: 1.0e-3
  Dz: 1.0e-5
  ν: 1.0e-3
  νz: 1.0e-5
  acc: 6
  atol: 1.0e-10
  rtol: 1.0e-6
  tf: 500
  video_length: 10
  video_fps: 60
```

## Periodic

https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/4ed3d7f2-b741-4584-bd00-f9c38ad38cb7


## Dirichlet
```yaml
  boundary: dirichlet
```
The initial state is a gaussian in the density field n.

https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/2d5521f9-a395-4b65-8e25-d077adf73119

runtime (GPU RTX 3060) ≈ 90h


# `hasegawa_mima_pspectral_2d`
Pseudo-spectral method of the Hasegawa-Mima model. This is the abiabatic limit of the Hasegawa-Wakatani model: when C→∞, we have n=ϕ.

The equation is expressed in the Fourier space.
$$\frac{\partial \phi_k}{\partial t} = - \frac{[\phi, \phi - \Delta \phi]_k + ik_yκ\phi_k}{1+k^2} - ν k^2\phi_k + \mathrm{forcing} \qquad \qquad νk^2 = ν_z \quad \text{if} \quad k_y=0 $$
Where the forcing term is a gaussian centered in `kx=0` and `ky=force_ky` with an amplitude `force_amplitude` and a random phase at each step.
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

# `hasegawa_wakatani_pspectral_3d`
Similar to `hasegawa_wakatani_pspectral_2d` but $k^2 = k_x^2 + k_y^2 + k_z^2$

```yaml
hasegawa_wakatani_pspectral_3d:
  grid_size: 128
  domain: 50
  ν: 2.0e-2
  νz: 1.0e-5
  D: 1.0e-2
  Dz: 1.0e-5
  atol: 1.0e-10
  rtol: 1.0e-10
  tf: 300
```

https://github.com/Yakumoo/hasegawa_wakatani/assets/26108275/8a98d794-c538-4834-8577-73a633184b9c