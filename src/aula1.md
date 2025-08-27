<html></html> Inicia/termina um documento em HTML.

<head></head> Define a área de cabeçalho, com
elementos não visualizáveis na página.

<body></body> Define a área visível do documento.

<title></title> Coloca o nome da página na barra de
título da janela.

<meta></meta> Meta ou "etiquetas" que, entre outras
coisas, descrevem o conteúdo do seu site
para os buscadores

Parágrafos
• Definidos pelo elemento <p>.
• Uma de suas características principais é ocupar horizontalmente todo o
espaço definido pelo elemento pai.
• Elemento de bloco

Cabeçalhos
• HTML possui hierarquia de títulos, são as tags: h1,h2,h3,h4,h5 e h6
• Utilizar com cautela, são utilizados como ranqueamento de página, por
exemplo: google, yahoo e Bing.
• O uso correto das tags faz parte das técnicas de SEO (Search Engine
Optimization), técnicas que ajudam a melhorar o rank da página dentro do
buscador
• Utilizar apenas uma tag <H1> por página
• Utilizar no máximo duas tags <h2> por página

Links
• Sites são formadas por um conjunto de páginas que estão interligadas de
alguma forma.
• Para permitir a navegação de uma página para outra utilizamos os links
• <a href=“caminho”>nome do link</a>
• Atributo target:
• _blank: Abre em uma nova janela ou aba
• _self: Abre na mesma janela ou frame
• _parent: abre em um frame pai da onde está o link
• _top: na mesma janela do documento

Âncoras
• São links que apontam para uma determinada seção dentro da própria página
na qual o link se encontra ou em outra página.
• Para isso devemos usar a tag <a> sem o atributo href, utilizaremos o atributo
name para indicar a seção
• <a name=“info”>Mais informação</a>
• <p><a href ="#info ">Veja mais informações </a></p>
• <p><a href =" pagina2.html#outra_ancora ">Âncora em outra página </a></p>
• <p><a href =" pagina2 html#outra_ancora ">Âncora em outra página </a></p>

Imagens
• Representada pela tag <img>
• Atributo src é utilizado para informar o caminho da imagem
• Exercício
• Crie um documento HTML em um arquivo chamado imagem.html que
contenha alguns elementos IMG

Tabelas
• Permite apresentar um conjunto de dados na forma de tabelas
• É utulizado a tag <table> e outras tags como:
• tr: Linha da tabela
• th: célula de cabeçalho
• td: célula
• Thead: cabeçalho
• Tfoot: rodapé da tabela
• Tbody corpo da tabela

Listas
• Existem três tipos de lista
• Lista de definição: utilizada para exibir definições de termos
• Lista ordenada: utilizada para exibir qualquer conteúdo de forma
ordenada
• Lista sem ordem: utilizada para exibir qualquer conteúdo sem ordenação

Listas
• Lista de definição
<dl >
<dt >K01 - Lógica de Programação </dt >
<dd >12 Conhecimentos em Lógica de Programação é o pré - requisito fundamental para
que uma pessoa consiga aprender qualquer Linguagem de Programação ...
</dd >
</dl>

• Lista ordenada
<ol>
<li>Ferver 600 ml de água em uma panela .</li >
<li>Retirar o macarrão do pacote .</li >
</ol>

• Lista sem ordem
<ul >
<li > Conhecimento de algum sistema operacional ( Windows / Linux / MacOS X)</li >
<li >Lógica de programação </li >
</ul >

Formulários
• Input
• Text
• Password
• Checkbox
• Radio
• Button
• Submit
• File
• Reset
• Image
• hidden

Formulários
• Select
• Textarea
• Label
• form

Estrutura básica
<!DOCTYPE HTML>
<html lang=”pt-br”>
<head>
<meta charset=”UTF-8”>
<title></title>
</head>
<body>
</body>
</html>

• Doctype
• O Doctype indica para o navegador e
para outros meios qual a
especificação de código utilizar.
• O Doctype não é uma tag do HTML,
mas uma instrução para que o
browser tenha informações sobre
qual versão de código a marcação foi
escrita.

• Lang
• O atributo LANG é necessário para
que os user-agents saibam qual a
linguagem principal do documento.


Novos tipos de campos
• Tel
• Search
• Email
• url
• Datas e horas
• datetime • date • month • week • time • datetime-local
• Number
• Range
• Color

Tipos de dados e validadores
• autofocus
• <input name=”login” autofocus >
• placeholder
• <input name=”q” placeholder=”Search here”>
• required
• <input name=”login” required>
• maxlength

Validadores
• pattern
• O atributo pattern nos permite definir expressões regulares de validação, sem Javascript:
<!DOCTYPE html>
<form>
<label for=”CEP”>CEP:
<input name="CEP" id="CEP" required pattern= "\d{5}-?\d{3}" />
</label>
<button type=”submit” >Enviar</button>
</form>

Correção Ortográfica
<!DOCTYPE html>
<html >
<body>
<p contenteditable="true" spellcheck="true">This is a praggagraph. It is
editable. Try to change the text.</p>
First name: <input type="text" name="fname" spellcheck="true">
</body>
</html>

Áudio
<audio src=”mus.oga” controls=”true” autoplay=”true” />
• Origens alternativas de áudio:
<audio controls=”true” autoplay=”true”>
<source src=”mus.oga” />
<source src=”mus.mp3” />
<source src=”mus.wma” />
</audio>

Vídeo
O uso de vídeo é muito semelhante ao de áudio:
<video src=”u.ogv” width=”400” height=”300” />
E com vários elementos source:
<video controls=”true” autoplay=”true” width=”400” height=”300”>
<source src=”u.ogv” />
<source src=”u.mp4” />
<source src=”u.wmv” />
<p>Faça o <a href=”u.mp4”>download do vídeo</a>.</p>
</video>
