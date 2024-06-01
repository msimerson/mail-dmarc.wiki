### 2024 MySQL schema updates

Notes:

- change `mail_dmarc` to the name of the MySQL database you are using.
- the varchar columns need to be widened to support the potential 4-byte width of unicode characters.


```sql
USE mail_dmarc;
ALTER DATABASE mail_dmarc CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

ALTER TABLE author CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
ALTER TABLE domain CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
ALTER TABLE report_error CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

ALTER TABLE author,
  MODIFY `org_name` varchar(1012) NOT NULL DEFAULT '',
  MODIFY `email` varchar(1020) DEFAULT NULL,
  MODIFY `extra_contact` varchar(1020) DEFAULT NULL;

ALTER TABLE domain,
  MODIFY domain VARCHAR 1012 NOT NULL DEFAULT '';

ALTER TABLE report_error,
  MODIFY error VARCHAR 1020 NOT NULL DEFAULT '';
```