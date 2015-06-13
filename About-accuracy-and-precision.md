### Accuracy & Precision

**What is accuracy?**

> the degree to which the result of a measurement, calculation, or specification conforms to the correct value or a standard.

**What is precision?**

> refinement in a measurement, calculation, or specification, especially as represented by the number of digits given.

So, precision is about how many digits after the comma you **should** support, given the context of the measurements. Accuracy is how close to the real value you expect to be.

> It is possible to read out very precise measurements of a sensor, but they need not be very accurate.

If you understand that phrase, you understand the difference between the two. Unfortunately, the two meanings continue to be used interchangeably, so it's up to you to understand what's meant in that context.

### Expected accuracy with the uav's GPS

The accuracy of a standard GPS is good enough for the navigation of the vehicle itself, but when you look at the real accuracy, it isn't all that great. GPS works by measuring the time of flight of signals coming from satellites. This means that in order to understand how the position determination works of a GPS, you can imagine as if each satellite has a big sphere around it. Every point on the hull of the sphere corresponds to a potential point you could be. When you put many of these spheres together and the satellites are not all in the same location, you can establish an estimate of where the receiver really is located.

There are a number of effects that cause errors in GPS. [Here's a link on wikipedia](https://en.wikipedia.org/wiki/Error_analysis_for_the_Global_Positioning_System) that lists the most important ones.

Most vehicle GPS's are L1 band only and of reasonable quality, which allows the vehicle's position to be accurate to about 5 meters. One shouldn't really expect more precision than 3 meters.

When there are high rise buildings, rock faces or metal buildings nearby, it's clear that the GPS signal can be severely affected, significantly reducing the quality.

Another issue that affects the precision of the position are the filtering settings on the device itself. Some GPS devices apply "pedestrian settings", where the Z component doesn't typically change as much, but the horizontal components X&Y may. The speed of the pedestrian is considered limited, so flying around with such a module is really dangerous. To be able to use a GPS on a moving vehicle, you should use the proper application area, so that the GPS filtering capabilities do not suppress the performance of the sensor capabilities, even if that accuracy isn't all that great.

There are some effects that are random in nature, so the position readings have an equal chance of being on the right or left or north or south. Other effects however are longer lasting and may cause a translation of the actual position in any direction for a longer amount of time. This means that you should be wary of a global shift in your data if you rely on the vehicle's GPS to determine the position of the camera.