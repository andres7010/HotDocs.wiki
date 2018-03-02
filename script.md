/ HIDE/SHOW fields depending on type of party selected

HIDE ALL

SHOW c_Type



IF c_Type = "P" // person

	SHOW c_First name

	REQUIRE c_First name

	SHOW c_Middle name

	SHOW c_Last name

	REQUIRE c_Last name

	SHOW c_Gender

	REQUIRE c_Gender

	HIDE  c_Organization name

	SHOW c_Street address

	SHOW c_City

	SHOW c_State

	SHOW c_Zip

	SHOW c_Phone number

	SHOW c_County 

	SET c_Full name TO c_First name + " " + SPACE( c_Middle name ) + c_Last name

END IF



IF c_Type = "O" // organization

	HIDE c_First name

	HIDE c_Middle name

	HIDE c_Last name

	HIDE c_Gender

	SHOW  c_Organization name

	REQUIRE c_Organization name

	SHOW c_Street address

	SHOW c_City

	SHOW c_State

	SHOW c_Zip

	HIDE c_County

	SHOW c_Phone number

	SET c_Full name TO c_Organization name

END IF

