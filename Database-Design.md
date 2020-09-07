# Database design
## Categories

| Field   |  Datatype | Example |
|:-----------------:|-----------|---------|
| CategoryID | Int NOT NULL AUTO_INCREMENT | 122 |
| CategoryName         | VARCHAR(100) NOT NULL   | 'Vitamins' |
| CategoryDescription  | VARCHAR(300) | "Capsules specially designed for athletes" |

## Products

| Field   |  Datatype | Example |
|:-----------------:|-----------|---------|
| ProductNumber	| Int NOT NULL | 11995 | 
| ProductName	| VARCHAR(100) NOT NULL | "A++ Probiotics 200 Capsules" |
| ProductDescription	| VARCHAR(300) | "Improve overall digestive functions" |
| Price	| DECIMAL(15,2) NOT NULL | "15.50" |
| CategoryID	| Int NOT NULL AUTO_INCREMENT | 110 |

## SalesRecords

| Field   |  Datatype | Example |
|:-----------------:|-----------|---------|
| SalesRecordNumber  | Int NOT NULL AUTO_INCREMENT | 14441 |
| SalesDate          | DateTime NOT NULL           | '07-09-2020' |


## SaleRecordDetails

| Field   |  Datatype | Example |
|:-----------------:|-----------|---------|
| SalesRecordNumber | INT NOT NULL AUTO_INCREMENT | 45366 |
| ProductNumber	| Int NOT NULL | 11995 |
| QuotedPrice	| DECIMAL(15,2) NOT NULL | 15.50 |
| QuantityOrdered | INT NOT NULL DEFAULT 0 | 3 | 


