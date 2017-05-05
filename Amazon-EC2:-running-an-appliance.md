According to http://docs.aws.amazon.com/vm-import/latest/userguide/vmimport-image-import.html

*  create bucket,
*  upload image to the bucket
*  add perms to the bucket
*  import image from the bucket

Create the "vmimport" role

`# aws iam create-role --role-name vmimport --assume-role-policy-document file://vmimport-role.json`

Add perms for S3 bucket

`# aws iam put-role-policy --role-name vmimport --policy-name vmimport --policy-document file://s3-perm.json`

Import the image

`# aws ec2 import-image --description "ManageIQ Fine Nightly 5/5" --license-type BYOL --disk-containers file://ec2-appliance.json`

Track progress

`# aws ec2 describe-import-image-tasks`
