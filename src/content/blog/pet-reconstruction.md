---
title: PET Reconstruction
description: ""
pubDate: 2026-11-16
draft: true
---






### Poisson realisation

A Poisson realisation is one random outcome of a counting process that follows the Poisson distribution. In PET, it means the actual sinogram you measure, as opposed to the sinogram you would expect on average.
## Consistency Conditions

### HLCC
Helgason–Ludwig Consistency Conditions

You look at the same object from many angles. Each projection is different, but they all come from one object, so they cannot be completely independent. HLCC describes the link between them using "moments" of each projection:
- **0th moment (M0):** the total sum of each projection. It must be **the same at every angle**, because you always see the same total activity.
- **1st moment (M1):** the "centre of mass" of each projection. It must follow **a·cos θ + b·sin θ**. Here (a, b) is the object's centre of mass, which is fixed for a static object.
- **Higher moments (n = 2, 3, …):** the n-th moment must be a polynomial of degree n in cos θ and sin θ

### John's Equation

The idea is that a 3d PET scanner measures more numbers than it needs (4 vs 3). So the numbers must have some rules to fit together. John's equation is that rule.

$$
p(s, \varphi, z, \delta) = \sqrt{1 + \delta^2} \int f\big(s\cos\varphi - l\sin\varphi,\; s\sin\varphi + l\cos\varphi,\; z + l\delta\big)\, dl
$$
$$
\;\frac{\partial^2 p}{\partial s\,\partial \delta} + \frac{\partial^2 p}{\partial \varphi\,\partial z} + s\,\delta\,\frac{\partial^2 p}{\partial z^2} = 0\
$$


Implicit Neural Representation (INR) uses neural network to represent a function of an image. It's smooth, derivable and has infinite resolution.  

I have experience with this because it was one of my approaches to represent the MRI of the knee cartilage during my bachelor's thesis. I also built a classifier on top of the weight of INRs of knees to predict possible ACL injury, but it did not work out well.

$$
(s, \varphi, z, \delta) \xrightarrow{\text{INR}} p
$$

MLP is a common choice because it's simple and small. The activation choice is SiLU. It can be differentiated as many times as you want. In John's Equation, we need 2nd derivative, so this feature comes into use.


![https://res.cloudinary.com/aiigdmpw/image/upload/v1795714810/sinogram.png](https://res.cloudinary.com/aiigdmpw/image/upload/v1795714810/sinogram.png)

One caveat is to use Fourier features before MLP. Without it, plain network learns sharp details very slowly (spectral bias). A sinogram has sharp edges. Fourier features give the network ready-made wavy patterns.