# [15장]let,const 키워드와 블록 레벨 스코프

1) 변수 중복 선언 허용
`var x = 1;
var y = 1; // 무시

var x = 100;
var y; // 무시

console.log(x); // 100
console.log(y); // 1`
