```
POST /bucket/create/
{
      bucketTitle(String),
      bucketContents(String),
      bucketDday(Date),
      bucketLocation(String)
}
```
```
GET /bucket/get/:bucketId
```
```
POST /bucket/update/:bucketId
{
      bucketId(Int),
      bucketTitle(String),
      bucketContents(String),
      bucketDday(Date),
      bucketLocation(String),
      bucketProgress(Tiny int)
}
```
```
POST /bucket/delete/:bucketId
{
      bucketId(Int)
}
```