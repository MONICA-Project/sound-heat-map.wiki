The model used to calculate the sound heat map is a simplified physical model. The main elements are:

* The loudspeakers on the venue are assumed point sources with an adjustable gain `A`. Each `i`-th loudspeaker produces the direct sound pressure at the `j`-th location

  ![f1]

  where `r_ij` is the distance from the `i`-th loudspeaker to the `j`-th point to predict the sound and `k=omega/c` is the wavenumber. The speed of sound `c` is model linearly as a function of the temperature `T` in Celsius

  ![f2]

* The first order reflections of the walls surrounding the venue are included as image sources with a reflection coefficient of 1.

  ![reflection diagram](https://raw.githubusercontent.com/MONICA-Project/sound-heat-map/master/docs/reflection.png)

  The sound field produced by these reflections is

  ![f3]

  where `N_w` is the number of walls.

The total sound field created by each loudspeaker to the receiver position is

![f4]

The gain `A` can adjusted by hand or fitted to the measured sound level `L_p` at the sound level meters locations such that

![f5]

where `N_s` is the number of loudspeakers and `N_r` is the number of sound level meters.

Once `A` is found, the sound level can be predicted at different locations `r'`.

[f1]: https://chart.apis.google.com/chart?cht=tx&chl=p%5Ed_%7Bi%2Cj%7D%3D%5Cfrac%7BA%7D%7Br_%7Bi%2Cj%7D%7D%5Cexp(-%5Ctext%7Bj%7Dkr_%7Bi%2Cj%7D)
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=c%3D20.05%5Csqrt%7B273.15%2BT%7D
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=p%5E%7Bref%7D_%7Bi%2Cj%7D%3D%5Csum_%7Bw%3D1%7D%5E%7BN_w%7D%5Cfrac%7BA%7D%7Br_%7B2%2Cijw%7D%7D%5Cexp(-%5Ctext%7Bj%7Dkr_%7B2%2Cijw%7D)
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=p_%7Bi%2Cj%7D%3Dp%5Ed_i%2Bp_%7Bi%2Cj%7D%5E%7Bref%7D
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=%5Ctext%7Bmin%7D_%7BA%7D%7C%7CL_p-20%5Clog_%7B10%7D%5Cleft(A%7B%5Csum_%7Bi%3D1%7D%5E%7BN_l%7D%5Csum_%7Bj%3D1%7D%5E%7BN_r%7D%5Csum_%7Bw%3D1%7D%5E%7BN_w%7D%5Cfrac%7B1%7D%7Br_%7Bijw%7D%7D%7D%5Cright)%7C%7C%0A
