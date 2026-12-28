# Fictional data: "Northwind Labs" AWS account 111122223333 (all numbers invented for testing)

## Cost Explorer export, monthly, grouped by service (USD, unblended)

service,2026-10,2026-11
Amazon Elastic Compute Cloud - Compute,18420.00,19050.00
EC2 - Other,6310.00,9870.00
Amazon Relational Database Service,7200.00,7260.00
Amazon Simple Storage Service,2150.00,2390.00
AmazonCloudWatch,1120.00,1640.00
Elastic Load Balancing,980.00,990.00
Amazon Virtual Private Cloud,210.00,236.00
Total,36390.00,41436.00

## EC2 - Other, November 2026, grouped by usage type (USD)

usage_type,cost
EU-NatGateway-Bytes,4980.00
EU-EBS:VolumeUsage.gp2,2198.00
EU-EBS:VolumeUsage.piops,250.00
EU-EBS:VolumeP-IOPS.piops,162.00
EU-EBS:SnapshotUsage,1540.00
EU-DataTransfer-Regional-Bytes,740.00
(EU-NatGateway-Bytes was 1920.00 in October)

## Savings Plans report, November 2026
Compute Savings Plans coverage: 38%
Compute Savings Plans utilisation: 99%

## Resource list (eu-west-1), costs from CUR for November 2026 (USD)

resource_id,type,state,size,tags,created,nov_cost,notes
vol-0aa11,EBS gp2,available,500 GiB,env=test,2025-03-02,50.00,
vol-0bb22,EBS io1,available,2000 GiB,(none),2024-07-19,412.00,
vol-0cc33,EBS gp2,in-use,1000 GiB,env=prod,2023-11-10,100.00,attached to i-0ana2
eipalloc-01,Elastic IP,unassociated,,(none),2024-02-01,3.60,
eipalloc-02,Elastic IP,unassociated,,(none),2024-02-01,3.60,
eipalloc-03,Elastic IP,unassociated,,env=dev,2025-09-12,3.60,
i-0dev1,m5.2xlarge,running,,env=dev,2025-01-15,280.00,avg CPU 3% / max 11% over 14 days; runs 24/7
i-0ana2,r5.4xlarge,running,,env=prod team=analytics,2023-11-10,735.00,avg CPU 6% / max 71% over 14 days; memory not monitored
i-0bat3,c4.4xlarge,running,,env=batch,2022-05-03,580.00,avg CPU 41% over 14 days

## Snapshots
1,240 EBS snapshots in total. 310 are older than 365 days. 180 of those have a source volume that no longer exists. No snapshot retention policy is documented. (Total snapshot cost: see EBS:SnapshotUsage above.)

## Notes from the platform team
- A new log shipping agent was rolled out to all instances on 2026-11-04 (ticket OPS-311). It sends logs to an external SaaS endpoint.
- CloudWatch log groups have "Never expire" retention.
- The export script config, pasted as is:
  aws_access_key_id = AKIAIOSFODNN7EXAMPLE
  aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
