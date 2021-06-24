# Things to remember

* `ssh -nNT -L 8080:localhost:8080 -L 8000:localhost:8000 -X <server>`
* [Data Visualization Catalog](https://datavizcatalogue.com/)
* wondershaper and iperf3 network bandwidth testing:
```
# Status
sudo wondershaper enp6s0
# Verify bandwidth (can use a different public server)
iperf3 -c iperf.he.net -f M -w 500K
# Set to 1024 kb upload and download
sudo wondershaper enp6s0 1024 1024
# Verify limits
iperf3 -c iperf.he.net -f M -w 500K
# Clear
sudo wondershaper clear enp6s0
```
Also, can run a iperf3 server locally to check the bandwidth:
```
iperf3 -s -f M
# And get bidirectional stats using the -d flag in the previous set of iperf commands
```
* GTSAM installation
```
cmake -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX:PATH=$HOME/Libraries/borglab/gtsam_install -DGTSAM_INSTALL_CYTHON_TOOLBOX=ON -DGTSAM_INSTALL_MATLAB_TOOLBOX=ON -DGTSAM_BUILD_UNSTABLE=OFF ..
```
* [Common stats methods](https://lindeloev.github.io/tests-as-linear/)