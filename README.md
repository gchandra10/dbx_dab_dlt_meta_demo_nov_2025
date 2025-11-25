# This is a POC for using DLT-META / VSCODE / DABS

```
databricks bundle validate
```

Deploys the files and copies the conf under volume automatically.

```
databricks bundle deploy -t dev
```

**Key files to note**

```
conf/
    onboarding.json
    expectations.json
    silver_query_people.json


resources/
    sample_job.job.yml

databricks.yml
```

**Under databricks.yml**

Remember to add these two sections. Whatever is referred under -source will be copied to this artifact path.

    artifact_path: /Volumes/${var.catalog}/${var.schema}/conf_files/${workspace.current_user.short_name}


    artifacts:
      dltmeta_conf:
        path: .
        files:
          - source: ./conf/onboarding.yml
          - source: ./conf/silver_query_people.json
          - source: ./conf/expectations.json
          - source: ./fixtures/people.csv

----

Optional item for this Demo. In actual project data will be populated from other services.

```
fixtures/
    people.csv
```
