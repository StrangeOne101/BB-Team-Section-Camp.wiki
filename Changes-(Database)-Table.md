# tbl_signup_changes_XX
A table to store all the data that has been changed by users. XX is the year

`` `ChangeID` INTEGER AUTO INCREMENT PRIMARY KEY`` - The PK ID

`` `UserID` INTEGER`` - The ID of the user that changed it

`` `FieldName` VARCHAR(30)`` - The name of the field changed

`` `Before` VARCHAR(512)`` - The value before the change

`` `After` VARCHAR(512)`` - The value after the change

`` `ChangeTime` DATETIME`` - The time of the change