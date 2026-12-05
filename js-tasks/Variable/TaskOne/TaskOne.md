# JavaScript Tasks: Variables and Naming

## Task 1: admin and name

Declare two variables: admin and name.

1. Assign the value "John" to name.
2. Copy the value from name to admin.
3. Show the value of admin using alert (must output "John").

### My answer

    let admin, name;

    name = "John";

    admin = name;

    alert(admin); // John

## Task 2: Giving the right name

1. Create a variable with the name of our planet. How would you name such a variable?
2. Create a variable to store the name of a current visitor to a website. How would you name that variable?

### My answer

    let ourPlanetName = "Earth";

    let currentUserName = "Mohamed";

## Task 3: Uppercase const?

Examine the following code:

    const birthday = '18.04.1982';

    const age = someCode(birthday);

Would it be right to use upper case for birthday? For age? Or even for both?

    const BIRTHDAY = '18.04.1982'; // make birthday uppercase?

    const AGE = someCode(BIRTHDAY); // make age uppercase?

### My answer

BIRTHDAY should be uppercase, because the value is hard-coded and known before the code runs.

age should stay lowercase, because it is calculated at run time, not written directly in the code
