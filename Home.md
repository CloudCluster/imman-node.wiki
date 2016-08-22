![ImMan](https://github.com/CloudCluster/imman-node/blob/develop/src/test/resources/imman-logo.png)

ImMan is a distributed system for caching and manipulation images stored on Amazon AWS S3.

The initial idea was just to save money on traffic from AWS S3 to the clients by caching the files on [DigitalOcean](https://www.digitalocean.com/) Droplets and distributing them from the droplets via [CloudFlare](https://www.cloudflare.com/) to the clients.

But since most the files were images, which some times require resizing, we've added the image manipulation feature right to the cache, and now we are saving money on storing the files as well, since we don't need to store resized images, only the originals.

The system is distributed by design, you can add as many nodes as you need and expend or reduce the size of your cluster later. 

This is how it works, and how much we save every month (based on the stats from one of the existing installations):

