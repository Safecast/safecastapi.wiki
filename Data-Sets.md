# Data published via api.safecast.org

All of the Bgeigie log files are uploaded to api.safecast.org. Additional pointcast fixed sensors publish data into this database.

### Daily export

[Current Safecast Radiation Dataset](https://api.safecast.org/system/measurements.tar.gz)

Complete Radiation dataset (zipped), updated daily. This is a large download.

# Data published via ingest.safecast.org

The ingest.safecast.org endpoint was developed for the new Solarcast project to support a much more flexible data model. The data stores for this app contain all the Solarcast data as well as data from pointcast and various fixed sensors.

### S3 export

Data is exported every hour to s3 available via standard S3 tools. For example with the aws cli: 

```
aws s3 ls s3://safecastdata-us-west-2/ingest/prd/s3raw/2017-10-01/
```

### Kibana export

Data that comes into ingest.safecast.org is also available in kibana at https://03a7d5abd1d836ffe2772e95abc7dd25.us-west-2.aws.found.io:9243 - currently this system requires an account to access but anyone is welcome. Please email [mat@schaffer.me](mailto:mat@schaffer.me) to request an account.