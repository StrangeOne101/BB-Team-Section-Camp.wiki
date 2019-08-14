These are SQL queries that are useful for extracting data from the database.

## Show all from Company
Brings a list of people registered from a certain company
### Query
```SELECT tbl_signups_17.FirstName, tbl_signups_17.LastName, tbl_companies.CompanyString, IF( tbl_signups_17.RegisteeType =1,  "Leader",  "Child" ) AS  `Type` 
FROM  `tbl_signups_17` 
INNER JOIN  `tbl_companies` ON tbl_signups_17.CompanyUnit = tbl_companies.CompanyUnit
WHERE LOWER(tbl_companies.CompanyString) = LOWER(@p0) AND tbl_signups_17.RegisteeType <= 1 ORDER BY Type, LastName```

### Args
Company `VARCHAR(30)`: The company to filter for

## Show company totals
Show how many from each company are registered (both leaders and children)

### Query
```SELECT tbl_companies.CompanyName AS `Company`, tbl_registee_types.TypeName AS `Type` , Count(tbl_signups_19.CompanyUnit) AS `Count` FROM `tbl_signups_19` INNER JOIN `tbl_companies` ON tbl_signups_19.CompanyUnit = tbl_companies.CompanyID INNER JOIN tbl_registee_types ON tbl_signups_19.RegisteeType = tbl_registee_types.TypeID WHERE tbl_signups_19.RegisteeType <= 3 GROUP BY tbl_companies.CompanyName, Type ORDER BY CompanyName, Type```

## Show dietary needs
Shows all people registered that have dietary requirements

### Query
```SELECT tbl_signups_17.FirstName, tbl_signups_17.LastName, tbl_companies.CompanyString, IF( tbl_signups_17.RegisteeType =1, "Leader",  "Child" ) AS `Type`, tbl_signups_17.FoodDetails FROM `tbl_signups_17`
LEFT OUTER JOIN `tbl_companies` ON tbl_signups_17.CompanyUnit=tbl_companies.CompanyUnit
WHERE tbl_signups_17.FoodDetails != "" AND tbl_signups_17.RegisteeType <= 1 ORDER BY Type, LastName```

## Show medical needs
Shows all people registered that have medical abilities we need to be aware of

### Query
```SELECT tbl_signups_17.FirstName, tbl_signups_17.LastName, tbl_companies.CompanyString, IF( tbl_signups_17.RegisteeType =1, "Leader", "Child" ) AS `Type` ,tbl_signups_17.MedicalDetails FROM `tbl_signups_17`
LEFT OUTER JOIN `tbl_companies` ON tbl_signups_17.CompanyUnit=tbl_companies.CompanyUnit
WHERE tbl_signups_17.MedicalDetails != "" AND tbl_signups_17.RegisteeType <= 1 ORDER BY Type, LastName```

## Show Pay Data
Shows who has paid and not paid, along with the reference numbers for everyone.

### Query
```SELECT tbl_signups_17.FirstName, tbl_signups_17.LastName, tbl_companies.CompanyString, tbl_signups_17.RefNo, tbl_signups_17.DatePaid, IF( tbl_signups_17.RegisteeType =1, "Leader",  "Child" ) AS `Type` FROM `tbl_signups_17`
LEFT OUTER JOIN `tbl_companies` ON tbl_signups_17.CompanyUnit=tbl_companies.CompanyUnit WHERE tbl_signups_17.RegisteeType <= 1 ORDER BY DatePaid, Type, LastName```

## Yet to pay
Show people that have yet to pay, excluding companies paying as a whole

### Query
```SELECT tbl_signups_19.FirstName, tbl_signups_19.LastName, tbl_registee_types.TypeName AS Type, tbl_companies.CompanyName AS Company, tbl_signups_19.Email, tbl_signups_19.ContactName FROM tbl_signups_19 INNER JOIN `tbl_companies` ON tbl_signups_19.CompanyUnit=tbl_companies.CompanyID INNER JOIN `tbl_registee_types` ON tbl_signups_19.RegisteeType = tbl_registee_types.TypeID WHERE tbl_signups_19.DatePaid IS NULL AND tbl_companies.PayingAsCompany = 0```

## Show Totals
Shows all people registered for camp. The number of leaders, children, and people not attending.

### Query
```SELECT tbl_registee_types.TypeName as `Type`, Count(tbl_signups_19.RegisteeType) AS `Count` FROM `tbl_signups_19` INNER JOIN tbl_registee_types ON tbl_signups_19.RegisteeType = tbl_registee_types.TypeID GROUP BY `Type````

## Update Date Paid (Part 1)
Gets a reference number and marks them as paid (using the current date as payment date)

### Query
```UPDATE tbl_signups_17 SET DatePaid = CURDATE() WHERE tbl_signups_17.RefNo = UPPER(@p0)```

### Args
ReferenceNo `VARCHAR(12)`: The reference number they used

## Update Date Paid (Part 2)
Gets a reference number and gets the person associated with it (along with their email).

### Query
```SELECT tbl_signups_17.FirstName, tbl_signups_17.LastName, tbl_signups_17.Email, tbl_companies.CompanyString AS `Company` FROM  `tbl_signups_17`
INNER JOIN `tbl_companies` ON tbl_signups_17.CompanyUnit = tbl_companies.CompanyUnit
WHERE tbl_signups_17.RefNo = UPPER(@p0)```

### Args
ReferenceNo `VARCHAR(12)`: The reference number they used

## Database Dump 
Gets all the data in the database in one readable table, ready to convert to CSV.

### Query
```SELECT tbl_signups_18.ID, tbl_signups_18.FirstName, tbl_signups_18.LastName, tbl_companies.CompanyName AS Company, tbl_registee_types.TypeName AS Type, tbl_signups_18.Email, tbl_signups_18.DOB, tbl_signups_18.Address, tbl_signups_18.Phone, tbl_signups_18.MobilePhone, tbl_signups_18.ContactName, tbl_signups_18.ContactPhone, tbl_signups_18.MedicalDetails, tbl_signups_18.FoodDetails, tbl_signups_18.CadetID, tbl_signups_18.DateRegistered, IF (tbl_signups_18.DatePaid IS NULL, "Not Yet Received", DatePaid) AS DatePaid, tbl_signups_18.RefNo, IF(tbl_signups_18.PhotoPerm=1,'Yes','No') AS PhotoPerm FROM tbl_signups_18 INNER JOIN tbl_companies ON tbl_signups_18.CompanyUnit = tbl_companies.CompanyID INNER JOIN tbl_registee_types ON tbl_signups_18.RegisteeType = tbl_registee_types.TypeID ORDER BY TypeID, CompanyID, LastName, FirstName```
