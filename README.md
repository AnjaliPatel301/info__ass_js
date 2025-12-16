1.Question: The perimeter of a rectangle is 230 cm. If the length is 70 cm, find breadth and area.

let perimeter = 230;
let length = 70;
let breadth = (perimeter / 2) - length;
let area = length * breadth;
console.log("Breadth =", breadth);
console.log("Area =", area);


2.Question: Area = 96 cm², breadth = 8 cm. Find length and perimeter.

let area = 96;
let breadth = 8;
let length = area / breadth;
let perimeter = 2 * (length + breadth);
console.log("Length =", length);
console.log("Perimeter =", perimeter);


3.Question: Find number of tiles required.

let tileArea = 13 * 7;
let regionArea = 520 * 140;
let tiles = regionArea / tileArea;
console.log("Number of tiles =", tiles);


4.Question: Find cost of tiling land.

let length = 300;
let width = 150;
let area = length * width;
let cost = (area / 100) * 6;
console.log("Cost =", cost);


5.Question: Find breadth, perimeter and area of park.

let totalCost = 1600;
let rate = 25;
let length = 20;
let perimeter = totalCost / rate;
let breadth = (perimeter / 2) - length;
let area = length * breadth;
console.log("Breadth =", breadth);
console.log("Perimeter =", perimeter);
console.log("Area =", area);


6.Question: Find area of triangle.

let a = 10;
let b = 9;
let perimeter = 36;
let c = perimeter - (a + b);
let s = perimeter / 2;
let area = Math.sqrt(s * (s - a) * (s - b) * (s - c));
console.log("Area =", area);


7.Question: Find height of triangle.

let base = 50;
let area = 500;
let height = (2 * area) / base;
console.log("Height =", height);


8.Question: Find base of triangle.

let area = 0.8 * 10000;
let height = 20;
let base = (2 * area) / height;
console.log("Base =", base);


9.Question: Area of equilateral triangle.

let side = 12;
let area = (Math.sqrt(3) / 4) * side * side;
console.log("Area =", area);


10.Question: Area of isosceles right triangle.

let side = 15;
let area = (side * side) / 2;
console.log("Area =", area);


11.Question: Find base and height.

let area = 320;
let ratioBase = 8;
let ratioHeight = 5;
let x = Math.sqrt((2 * area) / (ratioBase * ratioHeight));
let base = ratioBase * x;
let height = ratioHeight * x;
console.log("Base =", base);
console.log("Height =", height);


12.Question: Find other side and area.

let hypotenuse = 13;
let side1 = 12;
let side2 = Math.sqrt(hypotenuse * hypotenuse - side1 * side1);
let area = (side1 * side2) / 2;
console.log("Other side =", side2);
console.log("Area =", area);


13.Question: Find other leg.

let area = 184;
let leg1 = 16;
let leg2 = (2 * area) / leg1;
console.log("Other leg =", leg2);


13.Question: Find area of quadrilateral.

let diagonal = 46;
let h1 = 13;
let h2 = 10;
let area = (diagonal * (h1 + h2)) / 2;
console.log("Area =", area);


14,Question: Compare gardens.

let shellyArea = 22 * 15;
let rachelArea = 21 * 21;
let difference = rachelArea - shellyArea;
console.log("Bigger garden =", rachelArea > shellyArea ? "Rachel" : "Shelly");
console.log("Difference =", Math.abs(difference));



15.Question: Shelly has a rectangular garden of length 22 m and breadth 15 m. Her friend Rachel has a square garden of side 21 m. Whose garden is bigger and by how much?

let shellyArea = 22 * 15;
let rachelArea = 21 * 21;
let difference = rachelArea - shellyArea;

console.log(rachelArea > shellyArea ? "Rachel's garden is bigger" : "Shelly's garden is bigger");
console.log("Difference =", Math.abs(difference));


16.Question: Tina wants a new carpet for her rectangular dining room of 5 m by 7 m. How much carpet does she need?

let length = 7;
let width = 5;
let area = length * width;
console.log(area);


17.Question: Find the length of ribbon needed for a 3 m by 2 m display board.

let l = 3;
let b = 2;
let perimeter = 2 * (l + b);
console.log(perimeter);


18.Question: Ron jogs 10 rounds of a rectangular park 50 m by 30 m. Find distance in km.

let l = 50;
let b = 30;
let rounds = 10;
let distance = 2 * (l + b) * rounds / 1000;
console.log(distance);


18.Question: Compare volume of cube and cuboid.

let cubeVol = 7 ** 3;
let cuboidVol = 7 * 4 * 8;
console.log(cubeVol > cuboidVol ? "Cube" : "Cuboid");


19.Question: Find volume of ice-cream brick.

let volume = 25 * 10 * 8;
console.log(volume);


20.Question: Find number of bricks used to make a wall.

let brickVol = 15 * 8 * 5;
let wallVol = 1500 * 1000 * 800;
console.log(wallVol / brickVol);


21.Question: Find capacity of pond.

let capacity = 50 * 30 * 2;
console.log(capacity);


22.Question: Find number of cubical boxes.

let boxes = (15 / 3) * (9 / 3) * (12 / 3);
console.log(boxes);


23.Question: Find bricks required and cost.

let brickVol = 25 * 10 * 7.5;
let wallVol = 2000 * 200 * 75;
let bricks = wallVol / brickVol;
let cost = (bricks / 1000) * 900;
console.log(bricks, cost);


24.Question: Find area of path tiled with bricks.

let area = 100 * 24 * 15;
console.log(area);


25.Question: Find number of bricks needed for path.

let pathArea = 12000 * 240;
let brickArea = 24 * 15;
console.log(pathArea / brickArea);


26.Question: Find cost of tiling dining room.

let area = 20 * 15;
let cost = area * 5;
console.log(cost);


27.Question: Find price of carpet.

let price = 5 * 4 * 205;
console.log(price);


28.Question: Find number of square tiles.

let floorArea = 800 * 900;
let tileArea = 10 * 10;
console.log(floorArea / tileArea);


29.Question: Find number of rectangular tiles.

let floorArea = 200 * 400;
let tileArea = 5 * 8;
console.log(floorArea / tileArea);


30.Question: Find area of square with perimeter 200 m.

let side = 200 / 4;
console.log(side * side);


31.Question: Find area of garden excluding swimming pool.

let gardenArea = 150 * 150;
let poolArea = 25 * 25;
console.log(gardenArea - poolArea);


32.Question: Find usable area of garden with pathways.

let totalArea = 30 * 20;
let pathArea = (30 * 3) + (20 * 4) - (3 * 4);
console.log(totalArea - pathArea);


33.Question: Find area after adding walkway.

let trapezoidArea = 0.5 * (128 + 92) * 40;
let walkwayArea = 4 * 40;
console.log(trapezoidArea + walkwayArea);


34.Question: Find surface area of cylinder.

let r = 7.7;
let h = 12;
let area = 2 * Math.PI * r * (r + h);
console.log(area);


35.Question: Find surface area of cylinder.

let r = 15 / 2;
let h = 7;
console.log(2 * Math.PI * r * (r + h));


36.Question: Find diameter of cylinder.

let surface = 149;
let h = 6;
let r = surface / (2 * Math.PI * (h + 1));
console.log(2 * r);


367Question: Find surface area of cylinder.

let volume = 1287;
let r = 10;
let h = volume / (Math.PI * r * r);
let area = 2 * Math.PI * r * (r + h);
console.log(area);


37.Question: Find surface area of cylinder.

let r = 12 / 2;
let h = 9;
console.log(2 * Math.PI * r * (r + h));


38.Question: Find volume of cylinder.

let r = 5;
let h = 9;
console.log(Math.PI * r * r * h);


39.Question: Find volume of cylinder.

let r = 30 / 2;
let h = 50;
console.log(Math.PI * r * r * h);


40.Question: Find volume of cylinder.

let r = 2.25 / 2;
let h = 2.25;
console.log(Math.PI * r * r * h);


41.Question: Find cost of polishing base of cone.

let r = 3;
let area = Math.PI * r * r;
let cost = area * 10;
console.log(cost);


42.Question: Find 28th term of AP.

let a = -21;
let d = 3;
let n = 28;
console.log(a + (n - 1) * d);


43.Question: Find sum of 28 terms of AP.

let a = -21;
let d = 3;
let n = 28;
let sum = (n / 2) * (2 * a + (n - 1) * d);
console.log(sum);



