Welcome to the dot_github wiki!

```bash
mongo inbox --eval 'db.stix.findOne({type:"obs"},{fts:0,data_0:0,cv:0,versions:0,tg:0,bin:0,ord:0,"data.hash":0,"data.summary":0,"data.ulid":0,created_on:0,created_by_username:0,"data.etlp":0,created_by_organization:0,created_by:0})' > out.bson
```

```json
MongoDB shell version: 3.2.12
connecting to: inbox
{
	"_id" : "nc4soltra:Observable-27994f4c-0252-4842-9d57-122c5ce3f924",
	"data" : {
		"edges" : {

		},
		"idns" : "http://nc4.soltra.com",
		"api" : {
			"object" : {
```