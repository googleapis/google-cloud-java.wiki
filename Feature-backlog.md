The following table is a digest of features and enhancements requested through this repo's issue tracker.  Status will be updated periodically with requests following a typical cycle of backlog > planning > in-progress.

|API|Feature request detail|Issue URL(s)|Status|
|---|---|---|---|
|{Android}|Support signed android api keys|[#660](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/660)|backlog|
|all/multiple|script for updating main README from module README|[#753](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/753)|backlog|
|all/multiple|Idempotent methods: hide exceptions on retries if there is evidence the original operation succeeded|[#924](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/924)|backlog|
|all/multiple|add limits to utilities/add_snippets_to_file.py|[#1190](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1190)|backlog|
|all/multiple|support for DropWizard framework|[#1209](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1209)|backlog|
|all/multiple|use tested, merged code for *.md files|[#1324](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1324)|backlog|
|all/multiple|Better support protobuf's ByteString in ByteArray.|[#1763](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1763)|backlog|
|all/multiple|Create a linter for correct g-c-j usage|[#2018](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/2018)|backlog|
|all/multiple|Many of our API's would benefit if we designed to use JTA transactions API|[#2063](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/2063)|backlog|
|bigquery|Add support for etag checks|[#469](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/469)|backlog|
|bigquery|support loading a POJO or Map|[#1370](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1370)|backlog|
|bigquery|support for struct query parameters|[#1486](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1486)|backlog|
|compute|Enhance docs with possible values of Compute operation's .error.errors[].code|[#751](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/751)|backlog|
|compute|Consider moving Compute's ServiceAccount to core|[#958](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/958)|backlog|
|compute|add/update support for compute|[#1458](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1458) [#683](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/683)|backlog|
|compute|Async API for Cloud Compute|[#2043](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/2043)|backlog|
|datastore|Use try-with-resources for Transactions|[#49](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/49)|backlog|
|datastore|Make Objectify work with google-cloud-datastore|[#350](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/350)|backlog|
|datastore|support async non-blocking calls|[#493](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/493)|backlog|
|datastore|support TransactionOptions|[#677](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/677)|backlog|
|datastore|Make Key.toUrlSafe() consistent with the URL-safe key displayed in Google Cloud Datastore Console|[#1357](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1357)|backlog|
|datastore|Add Datastore mapping between POJO and Entity|[#2182](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/2182)|backlog|
|datastore|Datastore driver should support ID reservation|[#2693](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/2693)|backlog|
|logging|add fullLogName(String) method to LoggingOptions|[#1061](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1061)|backlog|
|logging|fluentd transport for Java logging handler|[#1130](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1130)|backlog|
|logging|Logging should support loggers besides JUL|[#1439](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1439)|backlog|
|pubsub|Support default project for Pubsub|[#1646](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1646)|backlog|
|pubsub|Allow changing/updating flow control at runtime|[#1669](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1669)|backlog|
|pubsub|Support publishing to dynamic topics|[#2080](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/2080)|backlog|
|pubsub|Make specifying project ID optional for PubSub Topic|[#2094](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/2094)|backlog|
|resourcemanager|Add "Organization" to gcloud-java-resourcemanager|[#319](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/319)|backlog|
|resourcemanager|Support parent in Project|[#419](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/419)|backlog|
|resourcemanager|Support UserCredentials|[#431](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/431)|backlog|
|resourcemanager|Remove check for "Unnamed" name in ProjectInfo.fromPb()|[#484](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/484)|backlog|
|resourcemanager|Provide builder for ProjectListOption.filter()|[#531](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/531)|backlog|
|storage|Provide a way to stream read/write requests using a single RPC call|[#72](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/72)|backlog|
|storage|Use setProjection in DefaultStorageRpc.compose|[#289](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/289)|backlog|
|storage|Add an option for crc32/md5 client side validation for Storage.readAllBytes|[#353](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/353)|backlog|
|storage|Use RetryHelper for batch operation|[#371](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/371)|backlog|
|storage|fail entire write of InputStream|[#1232](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1232)|backlog|
|storage|support for pub/sub notifications|[#1420](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1420)|backlog|
|storage|Batch copy for storage API|[#1628](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/1628)
|storage|Signed URLs for storage Blobs and Buckets|[#2702](https://github.com/GoogleCloudPlatform/google-cloud-java/issues/2702)|backlog|
|container|Google cloud container library|

## Eliminated from backlog  

|API|Feature request detail|Issue URL(s)|Status|Reason|
|---|---|---|---|---|
||||||
