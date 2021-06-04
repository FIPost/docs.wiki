# Integration Performance

### Retrieve packages
Tests retrieving packages from production gateway. The gateway calls the employee-service, the package-service and the location-service; each with their own database.

```sh
#bin/bash

iterations=2
timestamp_start=$(date +"%s")
for i in {0..$iterations}
do
  curl https://gateway.fipost.nl/api/locations/rooms
done
timestamp_end=$(date +"%s")

diff=$(($timestamp_start - $timestamp_end))
echo Requesting $i packages took: $(($diff / 60)) Minutes and $((diff % 60)) seconds                         
```