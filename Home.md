Welcome to the dailytask4 wiki!
Do the below programs in anonymous function & IIFE
Print odd numbers in an array
 annonyms function :

const printOddNumbers = function(arr) {
  arr.forEach(function(num) {
    if (num % 2 !== 0) {
      console.log(num);
    }
  });
};

printOddNumbers([1, 2, 3, 4, 5, 6, 7, 8, 9]);

IIFE:

(function(arr) {
  arr.forEach(function(num) {
    if (num % 2 !== 0) {
      console.log(num);
    }
  });
})([1, 2, 3, 4, 5, 6, 7, 8, 9]);


Convert all the strings to title caps in a string array:
Anonymous Function:


const convertToTitleCaps = function(arr) {
  const result = arr.map(function(str) {
    return str.charAt(0).toUpperCase() + str.slice(1);
  });
  
  console.log(result);
};

convertToTitleCaps(["hello", "world", "example"]);
IIFE:


(function(arr) {
  const result = arr.map(function(str) {
    return str.charAt(0).toUpperCase() + str.slice(1);
  });
  
  console.log(result);
})(["hello", "world", "example"]);




Sum of all numbers in an array:
Anonymous Function:


const sumOfNumbers = function(arr) {
  let sum = 0;
  arr.forEach(function(num) {
    sum += num;
  });
  
  console.log(sum);
};

sumOfNumbers([1, 2, 3, 4, 5]);
IIFE:


(function(arr) {
  let sum = 0;
  arr.forEach(function(num) {
    sum += num;
  });
  
  console.log(sum);
})([1, 2, 3, 4, 5]);

Return all the prime numbers in an array:
Anonymous Function:


const getPrimeNumbers = function(arr) {
  const primes = arr.filter(function(num) {
    if (num < 2) {
      return false;
    }
    for (let i = 2; i < num; i++) {
      if (num % i === 0) {
        return false;
      }
    }
    return true;
  });
  
  console.log(primes);
};

getPrimeNumbers([1, 2, 3, 4, 5, 6, 7, 8, 9]);

IIFE:



(function(arr) {
  const primes = arr.filter(function(num) {
    if (num < 2) {
      return false;
    }
    for (let i = 2; i < num; i++) {
      if (num % i === 0) {
        return false;
      }
    }
    return true;
  });
  
  console.log(primes);
})([1, 2, 3, 4, 5, 6, 7, 8, 9]);



Return all the palindromes in an array:
Anonymous Function:


const getPalindromes = function(arr) {
  const palindromes = arr.filter(function(str) {
    const reversed = str.split('').reverse().join('');
    return str === reversed;
  });
  
  console.log(palindromes);
};

getPalindromes(["level", "hello", "madam", "world", "racecar"]);
IIFE:

(function(arr) {
  const palindromes = arr.filter(function(str) {
    const reversed = str.split('').reverse().join('');
    return str === reversed;
  });
  
  console.log(palindromes);
})(["level", "hello", "madam", "world", "racecar"]);



Return median of two sorted arrays of the same size:
Anonymous Function:


const getMedian = function(arr1, arr2) {
  const merged = arr1.concat(arr2);
  const sorted = merged.sort(function(a, b) {
    return a - b;
  });
  const length = sorted.length;
  const mid = Math.floor(length / 2);
  
  if (length % 2 === 0) {
    const median = (sorted[mid - 1] + sorted[mid]) / 2;
    console.log(median);
  } else {
    console.log(sorted[mid]);
  }
};

getMedian([1, 3, 5], [2, 4, 6]);
IIFE:


(function(arr1, arr2) {
  const merged = arr1.concat(arr2);
  const sorted = merged.sort(function(a, b) {
    return a - b;
  });
  const length = sorted.length;
  const mid = Math.floor(length / 2);
  
  if (length % 2 === 0) {
    const median = (sorted[mid - 1] + sorted[mid]) / 2;
    console.log(median);
  } else {
    console.log(sorted[mid]);
  }
})([1, 3, 5], [2, 4, 6]);
Remove duplicates from an array:
Anonymous Function:


const removeDuplicates = function(arr) {
  const unique = arr.filter(function(value, index, self) {
    return self.indexOf(value) === index;
  });
  
  console.log(unique);
};

removeDuplicates([1, 2, 2, 3, 4, 4, 5]);
IIFE:

(function(arr) {
  const unique = arr.filter(function(value, index, self) {
    return self.indexOf(value) === index;
  });
  
  console.log(unique);
})([1, 2, 2, 3, 4, 4, 5]);
Rotate an array by k times:
Anonymous Function:

const rotateArray = function(arr, k) {
  for (let i = 0; i < k; i++) {
    arr.unshift(arr.pop());
  }
  
  console.log(arr);
};

rotateArray([1, 2, 3, 4, 5], 2);
IIFE:


(function(arr, k) {
  for (let i = 0; i < k; i++) {
    arr.unshift(arr.pop());
  }
  
  console.log(arr);
})([1, 2, 3, 4, 5], 2);

Print odd numbers in an array:

const printOddNumbers = (arr) => {
  arr.forEach((num) => {
    if (num % 2 !== 0) {
      console.log(num);
    }
  });
};

printOddNumbers([1, 2, 3, 4, 5, 6, 7, 8, 9]);
Output:

Convert all the strings to title caps in a string array:

const convertToTitleCaps = (arr) => {
  const result = arr.map((str) => {
    return str.charAt(0).toUpperCase() + str.slice(1);
  });
  
  console.log(result);
};

convertToTitleCaps(["hello", "world", "example"]);
Output:

["Hello", "World", "Example"]
Sum of all numbers in an array:
javascript
Copy code
const sumOfNumbers = (arr) => {
  let sum = 0;
  arr.forEach((num) => {
    sum += num;
  });
  
  console.log(sum);
};

sumOfNumbers([1, 2, 3, 4, 5]);
Output:

Return all the prime numbers in an array:
const getPrimeNumbers = (arr) => {
  const primes = arr.filter((num) => {
    if (num < 2) {
      return false;
    }
    for (let i = 2; i < num; i++) {
      if (num % i === 0) {
        return false;
      }
    }
    return true;
  });
  
  console.log(primes);
};

getPrimeNumbers([1, 2, 3, 4, 5, 6, 7, 8, 9]);
Return all the palindromes in an array:
const getPalindromes = (arr) => {
  const palindromes = arr.filter((str) => {
    const reversed = str.split('').reverse().join('');
    return str === reversed;
  });
  
  console.log(palindromes);
};

getPalindromes(["level", "hello", "madam", "world", "racecar"]);