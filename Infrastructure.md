We will use [PaaS](https://en.wikipedia.org/wiki/Platform_as_a_service) and [DBaaS](https://en.wikipedia.org/wiki/Cloud_database) cloud services not to spend too much resources in deployment and maintenance. These kind of services are very handy for startups and MVPs. We will save money for DevOPs and DBAs. All of them have very user-friendly dashboards, scaling just by clicking one button, free plans - this means that application can be launched without spending a penny.
Price estimations below heavily depends on the actual application traffic.

## Heroku
Node.js and React/Next.js applications will be hosted on [Heroku](https://www.heroku.com). Heroku has built-in [CI/CD](https://en.wikipedia.org/wiki/CI/CD) pipeline and auto scaling. It can automatically scale allocated resources up-to your limit if the website is having higher traffic than usual.  
* For the MVP we will need one Standard 1x dyno which will cost 25$ + 10$ for CI support per month.  
* For some millions of data entries after horizontally and vertically scaling our dynos we will need to spend around 500$ per month for Heroku. We will try multiple combinations of different dyno sizings and choose the best one. For example all combinations below cost 500$: 
1. 5 x (Standard 2x) + (Performance M)
1. (Performance L)
1. 10 x (Standard 1x)

![heroku_dyno_pricing](https://i.imgur.com/5A3YzSr.png)
  
## MongoDB
We will use [MongoDB atlas](https://www.mongodb.com/cloud/atlas) to host MongoDB database.
* MVP atlas will be free. 
* For some millions of data entries it will cost around 115$ per month. We will choose GCP as cloud service provider, us-east1 as a region, 1,7 GB RAM and 80 GB storage.    
80GB will be more than enough to store all the MongoDB 'collections' and 'documents'.  

![atlas_pricing](https://i.imgur.com/ahysTHv.png)
  
## AWS S3
* [AWS S3](https://aws.amazon.com/s3) will be completely free on day one.  
* For some millions of data entries if we estimate monthly image transfer to 20000 GB and total storage to 500 GB monthly pricing should be around 1800$.  
500 GB of storage will give us possibility to store 2.5 millions of data entries with a picture of size - 200 kb.
* Transfer pricing  
![transfer_pricing](https://i.imgur.com/JhQcm1d.png)
* Storage pricing  
![storage_pricing](https://i.imgur.com/hZoXTLt.png)
  
## Mobile application publishing costs
* [Mobile application publishing costs](https://www.quora.com/How-much-does-it-cost-to-publish-a-mobile-app)  
* App Store - 99 $/year  
* Play Store - 25 $ one time fee