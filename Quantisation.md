#Introcution
The aim of quantiation is to reduce the model size. 

Post-training quantisation does not require any changes to the designed network, which allows a previously trained network into a quantised network, such as 32-bit floating point or 16 bit floating point.

The image below shows the model size with no quantisation:
<p align="center">
<img src="https://github.com/ofithcheallaigh/masters_project/assets/11619696/ade85f99-c218-40e3-a427-3b999e3e813a">
</p>
From this, we can see that the size of the model is just over 5280 bytes.

The `Float16` quantisation results can be seen below:
<p align="center">
<img src="https://github.com/ofithcheallaigh/masters_project/assets/11619696/4d506ac5-46bb-453a-93d0-d149bdff180a">
</p>
From this, we can see that the size of the model is just over 5044 bytes.

While this is a reduction in size further work could be done to increase this optimisation.
