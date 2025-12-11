# AWS S3: Listing Files in a Folder

In Amazon S3, folders are just key prefixes. You can list files using the AWS CLI or SDKs.

---

## 1. Using AWS CLI

### List all files in a folder (including subfolders)

```bash
aws s3 ls s3://<bucket-name>/<folder-path>/ --recursive
```

* `<bucket-name>`: Your S3 bucket name.
* `<folder-path>`: Path to your folder inside the bucket.
* `--recursive`: Lists all files under the folder, including subfolders.

### List only files directly in a folder (no subfolders)

```bash
aws s3 ls s3://<bucket-name>/<folder-path>/
```

---

## 2. Using AWS CLI with JSON output

### List object keys in a folder

```bash
aws s3api list-objects-v2 --bucket <bucket-name> --prefix "<folder-path>/" --query "Contents[].Key"
```

* Returns a JSON array of object keys.
* Useful for scripting and automation.

### Filter to only top-level files

```bash
aws s3api list-objects-v2 --bucket <bucket-name> --prefix "<folder-path>/" --delimiter "/" --query "Contents[].Key"
```

* `--delimiter "/"` ensures only top-level objects are returned.

---

## 3. Using Python (`boto3`)

```python
import boto3

s3 = boto3.client('s3')
bucket_name = "<bucket-name>"
prefix = "<folder-path>/"

response = s3.list_objects_v2(Bucket=bucket_name, Prefix=prefix)
if 'Contents' in response:
    for obj in response['Contents']:
        print(obj['Key'])
```

* Lists all objects under the specified prefix.
* Can be extended for filtering or processing objects.

---

## 4. Notes & Tips

* S3 folders are **virtual**. Objects are stored with keys like `folder/subfolder/file.txt`.
* Always include the trailing `/` in the prefix to avoid listing unrelated keys.
* Use `--recursive` when you want all nested files.
* For scripting, `aws s3api` with `--query` provides structured output.
