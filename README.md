☁️ CloudWatch Logs to S3 Export Project

Export Apache HTTP access logs from EC2 to Amazon S3 using CloudWatch Logs log rotation

## 🎯 Project Overview

## 🏗️ Architecture
EC2 (Apache httpd) -> CloudWatch Agent -> CloudWatch Logs (httpd-access-log) -> S3 Export -> S3 Bucket (uday-s3-cloudwatch-logs)

## ⚙️ Steps Followed

### 1. Launch EC2 Instance
    - Amazon Linux 2023 instance launched
    - Apache httpd install chesi started
    - Security Group lo HTTP (Port 80) opened

### 2. Install & Configure CloudWatch Agent
     - CloudWatch Agent installed
     - `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json` in file log file path configure


```json
{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/httpd/access_log",
            "log_group_name": "httpd-access-log",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
3. Generate Trafficcurl localhost command through traffic generate did 
Access logs /var/log/httpd/access_log generated
4. Verify Logs in CloudWatchCloudWatch Console -> Log groups -> httpd-access-logLog Events lo GET / HTTP/1.1 403 logs shows
5. Export Logs to S3CloudWatch -> Log groups -> httpd-access-log -> Export to Amazon S3Time Range: 2026-11-15 to 2026-11-16S3 Bucket: uday-s3-cloudwatch-logsExport Task Status: COMPLETED
6. Verify in S3S3 Bucket uday-s3-cloudwatch-logs -> exportedlogs/ folder loFinal Exported File: 000000.gz (2970 B) successfully stored✅ 
Final OutputLog Group: httpd-access-logS3 Bucket: uday-s3-cloudwatch-logsExported File: 000000.gz📸 

### ScreenshotsScreenshots: folder have proofs.
          1.EC2 Instance Running
          2.CloudWatch Log Group
          3.Log Events
          4.S3 Exported Folder
          5.Final Exported File in S3

----uday