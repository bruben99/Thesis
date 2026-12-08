# Theory
To retrieve the surface of a freeform lens, theory is needed to understand the behavior of how light propagates and interacts with objects. As well as a way to quantify the energy transfer of light hitting a target. Where a target is defined by 



## Ray-Optics

The behavior of the propagation of light and interaction with free form lenses is best represented by the Maxwell's equations which describe the light as Waves [source]. However in the scope of this thesis, the interaction objects and propagating distances are much bigger in size than the wavelength of the light. This means that the light can be described by the ray optics model[source]. In ray optics some properties like polarization and diffraction are neglected. This makes the computation and modeling of ray optics way easier than the wave model of light. This model describes the propagation of light along rays. How the rays are bending is described by the Eikonal equation {numref'Eikonal'}[source: geometrical optics].

$$
\label{Eikonal}
\frac{d}{ds}\left( n(\vec{r},\lambda)\frac{d\vec{r}}{ds} \right) = \nabla n(\vec{r},\lambda)
$$

In this equation, $ds$ is the infinitesimal arc length of the ray path, $n(\vec{r},\lambda)$ is the index of refraction where $\vec{r}$ is the spatial coordinate and $\lambda$ the wavelength of the light. Thus, the index of refraction is both dependent on the medium the light is going through and the wavelength of the light itself.

In the scope of this project, only homogeneous media are considered with a constant refractive index. It follows that in equation {numref`Eikonal`}, the right-hand term $\nabla n(\vec{r},\lambda)=0$. This means that the only non-trivial solutions to equation are linear equations, so in other words the rays will follow straight lines. With this known, rays can be described using 6 coordinates of which 3 are the position coordinates of a point $\vec{r_0}$ that the ray will pass through and the other 3 the direction cosines of the direction vector $\vec{a}$.

$$
\label{Ray}
\vec{r} = \vec{r_0}+s\vec{a}
$$

When a ray encounters a different media with an index of refraction $n$, the ray will split up into a reflected ray and transmitted ray. The direction of the rays are determined by the Snells-Descartes Law{numref}'Snells-Law'. These directions are based on the principle of Fermat[source] which states that light will always travel between two points along the path that requires the least amount of time.

$$
\label{Snells-Law}
n_2 \vec{a_2} \times \vec{\gamma} = n_1 \vec{a_1} \times \vec{\gamma}
$$

Here, $n_i$ is the index of the refraction for medium $i$, $\vec{a_i}$ is the direction vector of the ray in each medium and $\vec{\gamma}$ is the unit vector normal to the boundary of the surface at the intersection point between the two mediums. In Figure {numref}'Simple_refraction' an example is given by a ray encountering a surface, where the ray splitting directions are given by Snells-Descartes Law{numref}'Snells-Law'


```{figure} figures/Simple_reflection_refraction model.png
:label: Simple_refraction
:width: 70%
:align: center

With a 
```
With the equations above a ray can be traced from source to a target. 

## Radiance/Irradiance
As described above light can be characterized using rays in the ray-optics model. While the ray propagates and interacts with objects it will transfer energy. The light which are photons each carry a discrete amount of energy $Q_p(\omega)$ measured in joules $[J]$ depending on the frequency of the light. Since sources emit a lot of photons per second it is better to describe this energy transfer with a radiant flux $\phi$ measured in Watts$\left[\frac{J}{s}\right]$ 

$$
\label{Energy flux}
\phi = \frac{dQ}{dt}
$$

Here $Q$ is the total energy emitted from a source and $t$ the time in seconds $[s]$. Radiant flux describes total energy emitted by a source or all energy that hit an object, however it cannot describe a spatial and directional distribution of light coming from for example an LED or hitting the sensor of a camera. To describe these there are two quantities, irradiance and radiance. The irradiance describes the radiant flux per unit area, compared to radiant flux this quantity says how much radiant flux passes through a specific unit area. Irradiance $E\left[\frac{W}{m^2}\right]$ is defined as the radiant flux differentiated to a surface area $A$ as seen in equation {numref}'Irradiance', where the surface area is the size of the source or the object of interest.

$$
\label{Irradiance}
E(\vec{r})=\frac{d\phi}{dA}
$$


--Add piece about solid angle, projected solid angle-- 
Subsequently, radiance describes the irradiance per unit projected solid angle, which is defined as in equation {numfer}'Radiance'. 

$$
\label{Radiance}
L(\vec{r},\Omega)=\frac{dE}{cos(\theta)d\Omega}
$$

Where $\theta$ is polar angle and $\Omega$ is the solid angle. The radiance not only describe how much flux goes through a unit area but also dependent on the direction the radiant flux is going. 




## Ray-Tracing

Since rays have a direction and each come from an infinite small area. The best way to describe what 

### Mitsuba

What is Mitsuba? explain forward/backward ray tracing

For the simulations Mitsuba is used, Mitsuba is a raytracing software 


### Differential Ray Tracing
What is differential ray tracing?
What advantage does it have in this case


## Surface-modeling
Describe (TH)Bsplines,
 
How do they work?
Figure of 1d basis functions to create any line

Why would you use them compared to other methods?