# Definição da Linguagem
A linguagem descrita neste documento foi baseada em portugol.

## Identificadores
Nome das variáveis devem começar com uma letra e conter apenas letras e dígitos.
## Tipos
1. Inteiro  

2. Decimal  

3. Cadeia
    * _Sequência de caracteres delimitada por aspas duplas_
## Operadores
1. Aritméticos  
> "+", "-", "/", "*"
2. Lógicos
> "&&", "||"
3. Relacionais
> ">", "<", ">=", "<=", "=="
4. Atribuição
> "="

## Condicional  
`    SE <expr bool> ENTÃO `
    `<instruções caso TRUE>`
    `SENÃO`
    `<instruções caso FALSO>`
    `FIM-SE`

## Repetição

`      PARA cont DE 1 ATE num FACA`
          `fatorial := fatorial * contador`
      `FIMPARA`

# Flex

As definições no flex são feitas no formato de NOME DESCRIÇÃO, onde essa descrição pode ser uma palavra ou uma expressão regular.
````
TIPO		    "int"|"float"|"string"
INTEIRO              [0-9]+
FLOAT	             [0-9]+\.?[0-9]+
STRING               \"([^\\\"]|\\.)*\"
IDENTIFICADOR        [_a-zA-Z][_a-zA-Z0-9]*  
...
````
Abaixo temos um trecho do código onde gera os retornos dependendo dos "matchs" que houverem entre o arquivo de entrada(ou do teclado) com os tokens definidos.

````
{TIPO}        	        {return TIPO;}
{INTEIRO}        	{strncpy(yylval.simbolo, yytext, 50); return INTEIRO;}
{FLOAT}        	        {strncpy(yylval.simbolo, yytext, 50); return FLOAT;}
{STRING}        	{strncpy(yylval.simbolo, yytext, 50); return STRING;}
{IDENTIFICADOR}         {strncpy(yylval.simbolo, yytext, 50); return IDENTIFICADOR;}
"\*"        		{return MUL;}
"/"         		{return DIV;}
"\+"         		{return ADD;}
"\-"         		{return SUB;}
"\>"			{return GRE;}
"\>="			{return GRET;}
"\<"			{return LOW;}
"\<="			{return LOWT;}
"\=="			{return EQU;}
"\||"			{return OR;}
"\&&"			{return AND;}
"\!"			{return NOT;}
"\("         		{return APAR;}
"\)"         		{return FPAR;}
"\n"         		{return EOL;}

%%
````


# Bison

```
%union 
{
    int number;
    char simbolo[50];
    struct No* no;
}
```

Declara a coleção de tipos de dados que os valores semânticos podem ter. Ao usar %union para especificar vários tipos de valor, você deve declarar o tipo de valor de cada símbolo não terminal para o qual os valores são usados.

```
%token INTEIRO
%token FLOAT
%token STRING
%token IDENTIFICADOR
...
```

Declare um símbolo de terminal (nome do tipo de token) sem precedência ou associatividade especificada.


````
%type<no> calc
%type<no> termo
%type<simbolo> MUL
%type<simbolo> DIV
%type<simbolo> SUB
%type<simbolo> ADD
...
````

Declare o tipo de valores semânticos para um símbolo não terminal entre <>.

## Gramática

Uma regra gramatical de Bison possui a seguinte forma geral:
````
resultado: componente
````
Onde resultado é o símbolo não terminal que esta regra descreve e os componentes são vários símbolos terminais e não terminais que são reunidos por esta regra.

As duas primeiras regras, que definem o símbolo calc, implementam um loop que lê uma expressão terminada por uma nova linha(EOL) e imprime seu valor. A definição de calc usa um idioma recursivo de duas regras comum para implementar uma sequência ou lista: a primeira regra está vazia e não corresponde a nada; o segundo adiciona um item à lista. A ação na segunda regra aciona a função imprimir_arvore em $ 2.

````
calc:
    | calc exp EOL { imprimir_arvore($2); }
````
A regra abaixo constrói uma exp composta por um fator ou uma exp menor conectada com um fator por um token de adição. Nessa produção, $1 e $3 se referem aos valores semânticos dos dois grupos de componentes, que são o primeiro e o terceiro símbolos no lado direito da regra (filhos). A soma (nó criado) é armazenada em $$ para que se torne o valor semântico da expressão de adição reconhecida pela regra. 

````
exp: fator                
    | exp ADD fator {
        No** filhos = allocar_filhos(3);
        filhos[0] = $1;
        filhos[1] = novo_no("+", NULL, 0);
        filhos[2] = $3;

		$$ = novo_no("exp", filhos, 3);
````
Para a subtração tanto quanto as operações comparativas e lógicas o raciocínio é análogo substituindo apenas o operador por exemplo:

````
      | exp GRE fator {
	No** filhos = allocar_filhos(3);
        filhos[0] = $1;
        filhos[1] = novo_no(">", NULL, 0);
        filhos[2] = $3;

        $$ = novo_no("exp", filhos, 3);
````

A regra seguinte constrói um fator composto por um termo ou uma fator menor conectada com um termo por um token de MUL. Nessa produção, $1 e $3 se referem aos valores semânticos dos dois grupos de componentes, que são o primeiro e o terceiro símbolos no lado direito da regra. A multiplicação é armazenada em $$ para que se torne o valor semântico da expressão de multiplicação reconhecida pela regra.

````
 fator: termo
    | fator MUL termo {
        No** filhos = allocar_filhos(3);
        filhos[0] = $1;
        filhos[1] = novo_no("*", NULL, 0);
        filhos[2] = $3;

        $$ = novo_no("fator", filhos, 3);

````

Análogo a regra de multiplicação, porém especificado para divisão, temos:

````
    | fator DIV termo {
        No** filhos = allocar_filhos(3);
        filhos[0] = $1;
        filhos[1] = novo_no("/", NULL, 0);
        filhos[2] = $3;

 	$$ = novo_no("fator", filhos, 3);
````

E por fim,a regra abaixo irá somente substituir os termo por identificador, inteiro, float ou string, ou seja, chamamos a função novo_no com NULL no paramêtro de filhos e 0 para o número, para indicar que são nós terminais(folhas) e não possuem filhos.

````
termo: IDENTIFICADOR { $$ = novo_no($1, NULL, 0);}
      | INTEIRO { $$ = novo_no($1, NULL, 0); }
      | FLOAT { $$ = novo_no($1, NULL, 0); }
      | STRING { $$ = novo_no($1, NULL, 0); }
````
## Árvore

Alocação e liberação de nó e filhos
````
No* allocar_no() {
    return (No*) malloc(sizeof(No));
}

No** allocar_filhos(int num_filhos) {
    return (No**) malloc(num_filhos * sizeof(No*));
}

void liberar_no(void* no) {
    free(no);
}
````

Função para criação de novos nós, recebe como entrada o token, o nó filhos e a quantidade dos mesmo. Dependendo do token esse novo nó pode ser um nó-pai ou uma folha
````
No* novo_no(char* token, No** filhos, int num_filhos) {
   No* no = allocar_no();
   snprintf(no->token, 50, "%s", token);
   no->filhos = filhos;
   no->num_filhos = num_filhos;

   return no;
}
````

Essa função faz a impressão da árvore, imprimindo primeiro a raiz e seus filhos recursivamente.

````
void imprimir_arvore(No* raiz) {
   if(raiz == NULL) { printf("***"); return; }
    printf("[%s", raiz->token);
    if (raiz->filhos != NULL)
    {
        
	imprimir_arvore(raiz->filhos[0]);
        imprimir_arvore(raiz->filhos[1]);
        imprimir_arvore(raiz->filhos[2]);

    }
    
    printf("]");

}
````