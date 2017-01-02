  Accessing Objects Properties with Variables
var myDog = "Hunter";
var dogs = {
Fido: "Mutt", Hunter: "Doberman", Snoopie: "Beagle"
}
var breed = dogs[myDog]; // "_****# Hunter****_",//It is should not "Hunter",I think it is "Doberman".
console.log(breed)// "Doberman"