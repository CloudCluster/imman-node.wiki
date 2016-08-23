![ImMan](https://github.com/CloudCluster/cloudcluster.github.io/blob/master/img/imman-logo.png)

ImMan is a distributed system for caching and manipulation images stored on Amazon AWS S3.

The initial idea was just to save money on traffic from AWS S3 to the clients by caching the files on [DigitalOcean](https://m.do.co/c/9e592545f7b6) Droplets and distributing them from the droplets via [CloudFlare](https://www.cloudflare.com/) to the clients.

But since most the files were images, which some times require resizing, we've added the image manipulation feature right to the cache, and now we are saving money on storing the files as well, since we don't need to store resized images, only the originals.

The system is distributed by design, you can add as many nodes as you need and expand or reduce the size of your cluster later. 

This is how it works, and how much we save every month (based on the stats from one of the existing installations):

In the beginning, everything was served right from AWS S3 Bucket:

![AWS](https://github.com/CloudCluster/cloudcluster.github.io/blob/master/img/CCIO-ImMan-AWS.png)

The cost was around $3,300 every month, which is almost $40K per year. And they say Amazon is cheap ;-)

[CloudFlare](https://www.cloudflare.com/) CDN easy to enable and it saves traffic, and money:

![CF](https://github.com/CloudCluster/cloudcluster.github.io/blob/master/img/CCIO-ImMan-CF.png)

Now the cost is around $1,550 per month or $18,600 per year. Thanks CloudFlare! But if we set the ImMan on [DigitalOcean droplets](https://m.do.co/c/9e592545f7b6), we'll have an image manipulation service and save even more traffic from AWS by caching those files:

![DO](https://github.com/CloudCluster/cloudcluster.github.io/blob/master/img/CCIO-ImMan-DO.png)

In this case we've spun up 10 1Gb Memory droplets and attached 300Gb of SSD Block Storage to each droplet. If we wouldn't be lazy and clean up existing resized images from the AWS S3 Bucket, we'd save even more, but the cost went down to $670 per month already, or about $8,000 for a year.

So, just by using ImMan we saved $10K per year comparing to AWS S3 - CloudFlare set up, or about $32K per year if we'd serve from AWS S3 directly.

Not bad at all!

Here are instructions [how to set up the ImMan Cluster](setup). But we've created an interactive [ImMan Set Up Tool](https://github.com/CloudCluster/imman-tools) to make your life easier. We still working on it, so it is not perfect, but it works and worth to try.