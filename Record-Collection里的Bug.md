以下代码进行测试运行后console里一直没有任何变化....
// Setup
var collection = {
    2548: {
      album: "Slippery When Wet",
      artist: "Bon Jovi",
      tracks: [ 
        "Let It Rock", 
        "You Give Love a Bad Name" 
      ]
    },
    2468: {
      album: "1999",
      artist: "Prince",
      tracks: [ 
        "1999", 
        "Little Red Corvette" 
      ]
    },
    1245: {
      artist: "Robert Palmer",
      tracks: [ ]
    },
    5439: {
      album: "ABBA Gold"
    }
};
// Keep a copy of the collection for tests
var collectionCopy = JSON.parse(JSON.stringify(collection));

// Only change code below this line
function update(id, prop, value) {
  
  if(value != ' '){
    if(prop != "tracks") collectionCopy[id][prop] = value;
    else if(prop == "tracks") collectionCopy[id][prop].push(value);
  }
  else delete collectionCopy[id][prop];
   
  return collection;
}

// Alter values below to test your code
update(1245, "tracks", "Addicted to Love");