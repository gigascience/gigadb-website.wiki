There are two Upstream projects on Gitlab, `gigadb-website` and `alt-gigadb-website`.
Together they represent an implementation of:
* An high availability strategy called "Hot Stand-By"  [1]
* A deployment strategy called "Blue/Green" [2]
* A failover strategy, AWS calls "Portfolio failover" [3]

The two infrastructures are meant to be identical and independent, and must run on two distinct regions. Each infrastructure has a role and they will swap roles upon blue/green deployment or incident failover.

| Gitlab project     | AWS profile | Local checkout name | AWS region              | current role | current release | status |
|--------------------| --- |---------------------|-------------------------| --- |-----------------|--------|
| gigadb-website     | Upstream | gigadb-upstream     | ap-east-1 (HK)          | current production             | v4.3.4          | OK     |
| alt-gigadb-website | UpstreamAlt | gigadb-alt-upstream | ap-southeast-2 (Sydney) | hot stand-by   | v0337-alt-upstream-beta          | OK     |

>**Note**: this table needs updating after each deployment or incident failover



[1] https://en.wikipedia.org/wiki/Hot_spare

[2] https://en.wikipedia.org/wiki/Blue–green_deployment

[3] https://aws.amazon.com/blogs/architecture/creating-an-organizational-multi-region-failover-strategy/