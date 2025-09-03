# How to run

## Meltano
Run ` poetry run meltano run tap-csv target-iceberg `

## Trino

run this if docker is runnig
dir `/Users/abhisheky/Documents/data-engineering/practice/pipeline/dbt/pipeline`
`docker exec -it trino trino`

## DBT
dir
`data-engineering/practice/pipeline/dbt/pipeline`
### Parse
`poetry run dbt parse`

### Clean
run this to clean dbt before running 
`dbt clean`

### Build
`poetry run dbt build`