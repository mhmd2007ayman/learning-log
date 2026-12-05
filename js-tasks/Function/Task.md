# JavaScript Tasks: Functions

## Task 1: Rewrite the function using ? or ||

Rewrite the function without if, in a single line, in two variants: with ? and with ||.

### My answer

    function checkAge(age) {
      return (age > 18) ? true : confirm('Did parents allow you?');
    }

    function checkAge(age) {
      return (age > 18) || confirm('Did parents allow you?');
    }

## Task 2: min(a, b)

Write a function min(a, b) which returns the least of two numbers.

### My answer

    function min(FirstNumber , SeconedNumber){
      return (FirstNumber<SeconedNumber)?FirstNumber : SeconedNumber;
    }

    console.log(min(2,1))

## Task 3: pow(x, n)

Write a function pow(x, n) that returns x in power n.

### My answer

    function pow(Number , power){
      let result = 1;
      for(i =1 ; i<=power; i++){
        result = result*Number;
      }
      return result
    }

    alert(pow(3,3))