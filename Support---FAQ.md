## A DAppNode package cannot find its docker-compose

It is possible that a folder package is deleted without it's package being deleted. This errors can appear in that situation 

<a href="https://ibb.co/e8f6Mp"><img src="https://preview.ibb.co/iz90gp/image.png" alt="image" border="0"></a>
<a href="https://ibb.co/hVgwMp"><img src="https://preview.ibb.co/itqqgp/image.png" alt="image" border="0"></a>

A solution is to remove the containers, an reinstall again (no data will be lost)

Run 
```
docker rm -f $(docker ps -a --format "{{.Names}}" | grep "DAppNodePackage-")
```