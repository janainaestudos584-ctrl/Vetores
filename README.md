<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Lista de Vetores</title>
</head>
<body>

<script>

// ===============================
// 1. Lista de Convidados
// ===============================

let amigos = ["Ana", "Carlos", "Julia", "Pedro", "Maria"];

document.write("<h2>1. Lista de Convidados</h2>");

for(let i = 0; i < amigos.length; i++){
    document.write(amigos[i] + "<br>");
}


// ===============================
// 2. A Soma de Tudo
// ===============================

let numeros = [10, 20, 30, 40, 50];
let soma = 0;

for(let i = 0; i < numeros.length; i++){
    soma += numeros[i];
}

document.write("<h2>2. Soma de Tudo</h2>");
document.write("Soma: " + soma + "<br>");


// ===============================
// 3. Caça ao Maior e Menor
// ===============================

let vetor = [];
for(let i = 0; i < 5; i++){
    vetor.push(Number(prompt("Digite um número:")));
}

let maior = vetor[0];
let menor = vetor[0];

for(let i = 1; i < vetor.length; i++){

    if(vetor[i] > maior){
        maior = vetor[i];
    }

    if(vetor[i] < menor){
        menor = vetor[i];
    }
}

document.write("<h2>3. Maior e Menor</h2>");
document.write("Maior número: " + maior + "<br>");
document.write("Menor número: " + menor + "<br>");


// ===============================
// 4. Filtrando os Pares
// ===============================

let numeros2 = [1,2,3,4,5,6,7,8,9,10];
let pares = [];

for(let i = 0; i < numeros2.length; i++){

    if(numeros2[i] % 2 == 0){
        pares.push(numeros2[i]);
    }
}

document.write("<h2>4. Filtrando os Pares</h2>");
document.write("Números pares: " + pares + "<br>");


// ===============================
// 5. Onde está o Wally?
// ===============================

let frutas = ["Maçã", "Banana", "Uva", "Laranja", "Manga"];

let busca = prompt("Digite uma fruta para buscar:");

let posicao = frutas.indexOf(busca);

document.write("<h2>5. Busca Linear</h2>");

if(posicao != -1){
    document.write("Fruta encontrada na posição: " + posicao + "<br>");
}else{
    document.write("Fruta não encontrada<br>");
}


// ===============================
// 6. De Trás para Frente
// ===============================

let numeros3 = [];

for(let i = 0; i < 5; i++){
    numeros3.push(Number(prompt("Digite um número:")));
}

document.write("<h2>6. Vetor Invertido</h2>");

for(let i = numeros3.length - 1; i >= 0; i--){
    document.write(numeros3[i] + "<br>");
}


// ===============================
// 7. Média da Turma
// ===============================

let notas = [];
let somaNotas = 0;

for(let i = 0; i < 5; i++){

    let nota = Number(prompt("Digite a nota do aluno:"));

    notas.push(nota);

    somaNotas += nota;
}

let media = somaNotas / notas.length;

let acimaMedia = 0;

for(let i = 0; i < notas.length; i++){

    if(notas[i] > media){
        acimaMedia++;
    }
}

document.write("<h2>7. Média da Turma</h2>");
document.write("Média da turma: " + media + "<br>");
document.write("Alunos acima da média: " + acimaMedia + "<br>");


// ===============================
// 8. Gerador de Múltiplos
// ===============================

let base = Number(prompt("Digite o número base:"));
let quantidade = Number(prompt("Digite a quantidade de múltiplos:"));

let multiplos = [];

for(let i = 1; i <= quantidade; i++){

    multiplos.push(base * i);
}

document.write("<h2>8. Gerador de Múltiplos</h2>");
document.write(multiplos + "<br>");


// ===============================
// 9. Juntando as Peças
// ===============================

let vetor1 = [1, 2, 3];
let vetor2 = [4, 5, 6];

let vetor3 = vetor1.concat(vetor2);

document.write("<h2>9. Concatenação</h2>");
document.write(vetor3 + "<br>");


// ===============================
// 10. Limpando os Repetidos
// ===============================

let repetidos = [1,2,2,3,4,4,4,5];

let semRepetidos = [];

for(let i = 0; i < repetidos.length; i++){

    if(!semRepetidos.includes(repetidos[i])){
        semRepetidos.push(repetidos[i]);
    }
}

document.write("<h2>10. Removendo Repetidos</h2>");
document.write(semRepetidos + "<br>");

</script>

</body>
</html>
