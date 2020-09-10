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

# UML
![DATABASE UML](https://raw.githubusercontent.com/DoubtAvatar-DP2/PHP-SRePS/master/wiki-media/DB-UML.png)

# Database creation

```SQL
CREATE DATABASE PHPSalesRecords;

use PHPSalesRecords;
```

```SQL
CREATE TABLE Categories (
    CategoryID INT NOT NULL AUTO_INCREMENT,
    CategoryName VARCHAR(100) NOT NULL,
    CategoryDescription VARCHAR(300),
    PRIMARY KEY(CategoryID)
);

CREATE TABLE Products (
    ProductNumber INT NOT NULL,
    ProductName	VARCHAR(100) NOT NULL,
    ProductDescription	VARCHAR(300),
    Price	DECIMAL(15,2) NOT NULL,
    CategoryID	INT NOT NULL AUTO_INCREMENT,
    PRIMARY KEY(ProductNumber),
    FOREIGN KEY(CategoryID) REFERENCES Categories(CategoryID)
);

CREATE TABLE SalesRecords (
    SalesRecordNumber INT NOT NULL AUTO_INCREMENT,
    SalesDate	DateTime NOT NULL,
    Comment     VARCHAR(200),
    PRIMARY KEY(SalesRecordNumber)
);

CREATE TABLE SaleRecordDetails (
    SalesRecordNumber INT NOT NULL AUTO_INCREMENT,
    ProductNumber INT NOT NULL,
    QuotedPrice DECIMAL(15,2) NOT NULL,
    QuantityOrdered INT NOT NULL DEFAULT 0,

    PRIMARY KEY(SalesRecordNumber, ProductNumber),
    FOREIGN KEY(SalesRecordNumber) REFERENCES SalesRecords(SalesRecordNumber),
    FOREIGN KEY(ProductNumber) REFERENCES Products(ProductNumber)
);
```

# Database modification
Start any SQL command by specifying the table being used
```SQL
use PHPSalesRecords;
```

## Add
### New category
```SQL
INSERT INTO Categories
(CategoryName, CategoryDescription)
VALUES('Vitamins', 'Capsules specially designed for athletes')
```

### New product
```SQL
INSERT INTO Products 
(ProductNumber, ProductName, ProductDescription, Price, CategoryID)
VALUES(11995, 'A++ Probiotics 200 Capsules', 'Improve overall digestive functions', 15.50, 110)
```

### New SalesRecord
```SQL
INSERT INTO SalesRecords
(SalesDate)
values (STR_TO_DATE("2018-06-12 10:34:09", "%Y-%m-%d %H:%i:%s"));
```

### New SaleRecordDetail
```SQL
INSERT INTO SaleRecordDetails
(SalesRecordNumber, ProductNumber, QuotedPrice, QuantityOrdered)
values (45366, 11995, 15.50, 20)
```
## Edit a record
### Edit a sale record detail
```SQL
UPDATE SaleRecordDetails SET QuantityOrdered = 10 where SalesRecordNumber = 45366 and ProductNumber = 11995
```

### Edit a sales record
```SQL
UPDATE SalesRecords SET SalesDate = STR_TO_DATE("2018-06-12 10:34:09", "%Y-%m-%d %H:%i:%s") WHERE SalesRecordNumber = 1
```
## Delete a record



