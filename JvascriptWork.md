
JavaScript Assignment Solutions
Submitted by: Josiane Iradukunda
Problem 1: Converting an Array of Objects into a Single Object

function transformToObject(arr) {
  return arr.reduce((acc, obj) => {
    acc[obj.id] = obj.name;
    return acc;
  }, {});
}

const users = [
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' },
  { id: 3, name: 'Charlie' }
];

const transformed = transformToObject(users);
console.log(transformed);
Problem 2: Grouping and Counting Items by Type

function groupByAndCount(arr) {
  let result = {};

  for (let item of arr) {
    let typ = item.type;

    if (result[typ]) {
      result[typ]++;
    } else {
      result[typ] = 1;
    }
  }

  return result;
}


const items = [
  { type: 'fruit' },
  { type: 'vegetable' },
  { type: 'fruit' },
  { type: 'fruit' },
  { type: 'vegetable' },
  { type: 'grain' }
];

const counts = groupByAndCount(items);
console.log(counts);
Problem 3: Flattening, Removing Duplicates, and Sorting an Array

function flattenAndUnique(arr) {
  let flatArray = arr.flat(Infinity);
  let uniqueElements = [...new Set(flatArray)];
  return uniqueElements.sort((a, b) => a - b);
}


const nestedArray = [1, [2, 3], 4, [2, [5, 1]], 3];
const result = flattenAndUnique(nestedArray);
console.log(result);

