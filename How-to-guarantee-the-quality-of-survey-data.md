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

### Time delay between photo trigger and actual shutter action

Many people fly with cameras that are externally triggered through some pulse of 3.3V or 5V on a port of the camera. in some cameras this causes the shutter to action immediately, in others it triggers the process for taking a picture, which actually has a delay of up to hundreds of ms before the shutter is actually actioned.

If you fly a multirotor at 5 m/s, then 100ms delay in taking a picture i a difference of half a meter. Not even talking about a fixed wing flying at 12 m/s or more. This delay should probably be taken into account, but it may be variable.

Another issue is that the frequency of the readouts of the GPS of many vehicle GPS's is only up to 5Hz. This means that a new position is only available every 200 ms. For navigation that's no problem, but in the worst case you're 300 ms off, which is 1.5m on a multirotor travelling at 5 m/s, **plus** the accuracy of the GPS. 

If you're using a camera with GPS, it's usually mounted under or within the vehicle where GPS reception is pretty bad. That means that the positions derived from there are not usually good. The other issue is that such GPS readings use a filtering method calibrated for pedestrians and you'll see large deviations in the final processing just after the vehicle has taken a turn. The GPS position appears to not being able to make the turn and causes large deviations.

### Good news

It all sounds like bad news up to now, but as indicated before, there are many error components in the signal that are binomially distributed. This means they're well randomized and could be on the left or right, north or south from the actual position. When you take a very, very large number of sensor readings, eventually these random error components get cancelled out and after many readings, you'll asymptotically converge to the actual reading as long as the environment doesn't change (that means, fixed sensor position, static world). 

In the worst case, nothing is fixed, so the readings are unreliable with a known error component including the random error. In the best case, both the world and the sensor are fixed and you converge.

In photogrammetry, it's an inbetween case. The world that's being surveyed is pretty much static with some dynamic changes here and there (vegetation movements caused by wind, people leaving, cars passing by), but the majority of points being analyzed don't move for the duration of the mission.

The vehicle itself is moving though, which in this case means the camera's position and attitude changes continuously. Once you figure out a camera position though, the observed points from that camera should be relatively consistent, except for the constant, consistent errors that may apply.

All this means that in practice, even though the accuracy of a single reading from a GPS may be 5 meters, as soon as you fly through an area and take 200-300 readings (the photo positions), a large component of the random errors get cancelled out and your accuracy will therefore have improved by quite a bit. Usually the photogrammetry software prints the observed standard deviation in the model after processing.

### Model accuracy

When the photogrammetry software prints "0.7m error", this means that by considering all the points together, the root mean square error of the data was found to be 0.7m. This error doesn't refer to the absolute location of the model in the real world, but only to the consistency of the model itself. So it can be considered a measure of the quality of the model, whether that is the 2D orthomosaic or the 3D point cloud.

0.7m sounds great, but it's not an upper limit. At the same time that you have many points better than 0.7m precision, you also have many points that deviate more than 0.7m, or it would never be 0.7m average.

You should nowadays be able to achieve about 1x GSD RMSE in your model. So if you have 2cm / pixel, your model error shouldn't be larger than 2cm horizontally. Vertically it's about 3x GSD.

### Absolute accuracy

Absolute accuracy is related to how your model is located correctly in real world coordinates. How does this work?

In photogrammetry, you collect real world data in two ways:
* The photos. What you snap there is really there and you can post-process it. 
* The ground control points. You make attempts to acquire these points with as high accuracy as possible.

If the photos are sharp, then usually you'd get really good results for the model. However, if the ground control points you're collecting deviate a lot, than the model may be located incorrectly in real world space. 

One example here is that the altitude tends to be inaccurate for GPS readings. Altitude in GPS is usually 2-3x worse vs. the horizontal position accuracy.

This means that besides the model being somewhat offset from the horizontal position, it may also be slightly tilted if one of the position had a higher elevation reading. Such tilts can cause large deviations in contour lines for example.

### Accuracy concerns

The concern you should have about the model accuracy is the concern of scale. If the model accuracy is far off, then any measurements you take (distance, volume) will be off as well.

The concern you should have about absolute accuracy is only how well it is positioned in the actual world location. If you use algorithms that use an external reference plane or elevation reference (sea level for example), then deviations in absolute accuracy are also not desirable.

### High accuracy GPS tools

So using the vehicle's GPS is great for a quick "reconnaisance run", but I doubt whether it can be used for serious engineering work, because the elevation and horizontal position needs to be pretty precise.

There are expensive GPS units on the market ($25k and upwards) which can take position measurements to really good accuracies in the centimeter range. There are "RTK networks"  for example that broadcast the corrections to be applied and some of these expensive receivers can connect to those.

These receivers are more expensive, because they're dual band (L1+L2), which allows them to compensate for ionospheric delays almost instantly and have very sensitive, high-quality antennas that are better able to reject multicasting effects. They can achieve highly accurate positions in about 10 minutes.

### RTK, RTKLIB and low cost modules

RTK (Real Time Kinematics) is a method to derive high quality points by not only receiving the signal from the satellite (the "data"), but also measure the phase of the signal to improve the accuracy of the measurements. It can be applied to both L1 and L1+L2 receivers. However, dual-band receivers can cancel some errors instantly because they measure at different frequencies, which means that L1 receivers typically take more time to establish a good fix. 

There are RTK networks or base station with a known reference that can be used. In such cases, even L1 receivers are good matches to be used with those, assuming that the L1 receiver is statically positioned. 

RTK is a good method for collecting static ground control points. You simply connect to one of the networks or the reference station and you should get a good fix in about 2 minutes, assuming a good view of the sky. L1 receivers, once again, take more time and it's easy to lose the fix for these modules. 

RTK therefore usually works with two modules: one is the reference and may or may not be part of your setup. The other one is called the "rover" and is statically positioned in different locations for some time or actually kinematically moving. 

Because RTK uses the phase of the signal to improve the accuracy, you need modules that emit the raw data of the module describing the signal received by the satellites. There are very few GPS modules that actually do this. Also, the modules need to use a more sensitive antenna than is normally commercially available to reduce the time-to-fix and get better data from the available satellites.

Assuming you have access to such a module and an antenna, you can use "RTKLIB" as a means to collect raw data (and store it). It can process the data to provide insight into the current position in "real-time", but I found that post-processing the raw data after the fact gives a much better eventual precision. I'm only using RTKLIB to collect static ground control points. As indicated before though, you need access to a reference station that has a known position.

### Establishing reference station

If there's no reference station you can connect to in order to receive a stream of correction data, you can establish one yourself. If you have a dual-band module, then this doesn't take as much time as an L1 one.

The reference station is established by collecting hours and hours of GPS data in a single location; the more the better. Then you run the data through a "static PPP" processing run, which in the end gives you the final calculated position. "static" because you're not supposed to move this base reference station and PPP.

In post processing you can also derive the positions of other modules around the field, but you can only do this if the reference station is receiving and recording data at the same time as the rover modules.

The idea here is that the reference station records at least 2 hours, which should converge to a position of about 50cm already. Then you read out the reference position and reuse the same file to do a processing run, where you now use the position as a reference to determine the error correction to be applied to the other rover readings.

Because you use a reference station, RTK readings and post processing sessions are relative. You apply an estimate of a position to the base station (which, yes, may be slightly wrong) but all other rover positions are relative to that (minus potential large errors that could creep up due to integer ambiguities. beware!), so will have the same absolute error, but will be accurate to centimeter level in relation to the base station.

In other words, with these positions from simple L1 RTK modules you will be able to get correct scale for the entire model, but the entire model may be off by the absolute error of the reference base station. However, your model will never be tilted, nor have varying scale. This is very different when you collect the ground control points using independent, inaccurate GPS readings.

### Cross validation

Cross validation is the method used to validity the built model with the collected data is correct and to measure the variation of the error inbetween the ground control points for example. Of particular interest is the error that can be expected inbetween control points. When you build the model, it's pretty obvious that the error close to a control point will be very small. What's not often well quantified is the error that can be expected between the points or at a reasonable distance away from there.

### Ground control planning

Most photogrammetric post-processing software only requires 5 control points to initiate processing. This doesn't mean that 5 GCP's is always enough for every mission.

How many points are really needed depends on a number of factors:
* the quality of the camera sensor, the optics and the amount of distortion of the lens
* the size of the area to be surveyed
* the accuracy of the method for determining the ground control points
* the amount of vegetation and other 'dynamic' objects in the survey area like water
* if there are uniform areas in the survey area, like sand of exactly the same color

### Rules of thumb

* The expected horizontal accuracy of your model is about 1x the GSD.
* The expected vertical accuracy of your model is about 3x the GSD.
* The accuracy is a mean, so inbetween ground control points you should expect the error to increase up to 3x the GSD, depending the distance. This means you need to establish a correct distance between ground control points, which depends on camera quality, whether you have obliqueness in images, etc.
