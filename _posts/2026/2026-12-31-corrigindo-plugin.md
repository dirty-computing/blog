---
layout: post
title: "Corrigindo um sutil bug no meu plugin Jekyll"
author: "Jefferson Quesado"
tags: meta jekyll ruby
base-assets: "/assets/corrigindo-plugin/"
---

Que o Jekyll oferece um sistema de plugins bem interessante já é de
conhecimento de quem frequenta aqui o blog. Estava escrevendo um post sobre uma
outra coisa meta e precisei usar uma estrutura muito semelhante ao que foi
usado nas publicações
[Debandada de coelhos! Invertendo a direção de uma animação de background usando CSS e HTML]({% post_url 2025/2025-08-01-bunny-stampede %})
e também
[Linkando post com arquivo do GitLab]({% post_url 2024/2024-02-10-link-post-file %}):
exibir o que eu escrevi e em seguida exibir o resultado. Basicamente o
`verbatim_etc` criado no debandada de coelhos.

E uma coisa me chamou a atenção no começo: a estrutura de ambas as postagens é
basicamente igual, mas eu não fiz backport do linkando post com arquivo. E,
bem, talvez um dia eu o faça pra ficar bonito. Mas aí entrou um problema: eu
queria fazer justamente essa questão do linkando post (escrevendo código
Liquid) para exibir como ele renderiza, e tentei usar o `verbatim_etc`.

# O sintoma

Eu estava trabalhando um post sobre o `slugify` (problema de link com um
[post específico do Camilo]({% post_url 2025/2025-08-02-temas_com_css %}), que
ele fez a meu pedido pro Computaria). E se eu estava precisando trabalhar com o
`slugify`, eu queria mostrar justamente o comportamento do `slugify`. Então
desenhei um uso com o `verbatim_etc`, tal qual no linkando post:

```liquid
{%- raw -%}
{% verbatim_etc liquid %}
{% endraw %}
{{ "%7B%25 raw %25%7D" | url_decode }}
{%- raw -%}
`{{ page.url | slufigy }}`
{% endraw %}
{{ "%7B%25 endraw %25%7D" | url_decode }}
{%- raw -%}
{% endverbatim_etc %}
{% endraw %}
```


E, bem, fica assim:

{% verbatim_etc liquid %}
{% raw %}
`{{ page.url | slufigy }}`
{% endraw %}
{% endverbatim_etc %}

Até aqui parece... tudo ok, né? Até o momento em que faço uma ligeira mudança
para a visualização:

```liquid
{%- raw -%}
{% verbatim_etc liquid %}
{% endraw %}
{{ "%7B%25 raw %25%7D" | url_decode }}
{%- raw -%}
{{ page.url | slufigy }}
{% endraw %}
{{ "%7B%25 endraw %25%7D" | url_decode }}
{%- raw -%}
{% endverbatim_etc %}
{% endraw %}
```

E o resultado que isso gera é:

<p></p>
<div class="language-liquid highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="cp">{{ "%7B%7B" | url_decode }}</span><span class="w"> </span><span class="nv">page</span><span class="p">.</span><span class="nv">url</span><span class="w"> </span><span class="p">|</span><span class="w"> </span><span class="nf">slufigy</span><span class="w"> </span><span class="cp">{{ "%7D%7D" | url_decode }}</span>
</code></pre></div></div>
<p></p>

<table>
  <tbody>
    <tr>
      <td></td>
    </tr>
  </tbody>
</table>

Hmmm, ficou difícil visualizar tudo? Pois bem, deixa eu colocar aqui o HTML
gerado então:

```html
{%- raw -%}
<p></p>
<div class="language-liquid highlighter-rouge"><div class="highlight"><pre class="highlight"><code><span class="cp">{{</span><span class="w"> </span><span class="nv">page</span><span class="p">.</span><span class="nv">url</span><span class="w"> </span><span class="p">|</span><span class="w"> </span><span class="nf">slufigy</span><span class="w"> </span><span class="cp">}}</span>
</code></pre></div></div>
<p></p>

<table>
  <tbody>
    <tr>
      <td></td>
    </tr>
  </tbody>
</table>
{% endraw %}
```

# Entendendo o que ocorreu

Sim, surgiu uma tabela do mais absoluto nada! Mas, não era só isso. Expansões
simples funcionavam:

{% verbatim_etc liquid %}
{% raw %}
{{ page.url }}
{% endraw %}
{% endverbatim_etc %}

Afinal, eu precisei usar expansões simples com o `verbatim_etc`, como no
[Fazendo bootstrapping de tabelas aqui no blog]({% post_url 2026/2026-01-23-tabelas-md-css %}),
enquanto eu testava os limites do Kramdown.

Então foi aí que percebi! O problema era o `|`! Sim, de algum modo era ele quem
estava gerando a encrenca! Mas... como? Bem, vamos investigar.

Eu sou uma pessoa de hábitos simples, e sei que nem sempre teremos ao alcance
um debugger compatível. Logo, nada como fazer um "debug" com prints, né? Peguei
minha definição do bloco:

```ruby
          class VerbatimEtc < Liquid::Block
            def initialize(tag_name, markup, tokens)
              super

              @lang = markup.strip
            end

            # https://talk.jekyllrb.com/t/markdown-parsing-order-in-custom-liquid-tags/4397/3
            def render(context)
              code = super.to_s.strip

              site = context.registers[:site]
              converter = site.find_converter_instance(::Jekyll::Converters::Markdown)

              rendered = Liquid::Template.parse(converter.convert("""
{{ "%7B%25 raw %25%7D" | url_decode }}
\`\`\`#{@lang}
#{code}
\`\`\`
{{ "%7B%25 endraw %25%7D" | url_decode }}

#{code}
              """)).render(context)

              rendered
            end
          end
```

E coloquei algumas linhas de depuração:

```ruby
          class VerbatimEtc < Liquid::Block
            def initialize(tag_name, markup, tokens)
              super

              @lang = markup.strip
            end

            # https://talk.jekyllrb.com/t/markdown-parsing-order-in-custom-liquid-tags/4397/3
            def render(context)
              code = super.to_s.strip

              site = context.registers[:site]
              converter = site.find_converter_instance(::Jekyll::Converters::Markdown)

              puts """
              Olha o code passado:

              #{code}
              """

              rendered = Liquid::Template.parse(converter.convert("""
{{ "%7B%25 raw %25%7D" | url_decode }}
\`\`\`#{@lang}
#{code}
\`\`\`
{{ "%7B%25 endraw %25%7D" | url_decode }}

#{code}
              """)).render(context)

              puts """
              Olha o resultado:

              #{rendered}
              """

              rendered
            end
          end
```

E foi aqui que eu pude perceber a primeira vez a presença da tabela! Sabia
explicar? Ainda não, mas sabia que existia. Então fiquei pensando... o que gera
tabelas em markdown? Normalmente? Bem, a barra vertical (vulgo `|`, para alguns
chamam de "pipe" por vício de linguagem) é usado para denotar os limites das
tabelas! Mas por que então ele estava renderizando aquilo como uma tabela? Até
parece que o Liquid não estava sendo processado...

Então voltei ao código:

```ruby
rendered = Liquid::Template.parse(converter.convert("""
    ....
""")).render(context)
```

Será que ele primeiro está passando o processador de markdown, e isso portanto
gera a tabela e impede o Liquid de atuar? E será que é por conta disso que
colocar entre backticks resolvia, já que o markdown deixava de entender como
tabela e passava a ler literal?

Uma coisa que poderia fazer sentido... afinal, lendo de dentro pra fora,
primeiro eu rodo o markdown, para então pegar a saída do markdown e passar pro
Liquid. Então, como criatura de hábitos simples que sou, resolvi testar a
hipótese, ainda imprimindo no terminal:

```ruby
          class VerbatimEtc < Liquid::Block
            def initialize(tag_name, markup, tokens)
              super

              @lang = markup.strip
            end

            # https://talk.jekyllrb.com/t/markdown-parsing-order-in-custom-liquid-tags/4397/3
            def render(context)
              code = super.to_s.strip

              site = context.registers[:site]
              converter = site.find_converter_instance(::Jekyll::Converters::Markdown)

              puts """
              Olha o code passado:

              #{code}
              """



              rendered = Liquid::Template.parse(converter.convert("""
{{ "%7B%25 raw %25%7D" | url_decode }}
\`\`\`#{@lang}
#{code}
\`\`\`
{{ "%7B%25 endraw %25%7D" | url_decode }}

#{code}
              """)).render(context)

              rendered2 = converter.convert(Liquid::Template.parse("""
{{ "%7B%25 raw %25%7D" | url_decode }}
\`\`\`#{@lang}
#{code}
\`\`\`
{{ "%7B%25 endraw %25%7D" | url_decode }}

#{code}
              """).render(context))

              puts """
              Olha o resultado antigo:

              #{rendered}
              """

              puts """
              Olha o resultado 2:

              #{rendered2}
              """

              rendered
            end
          end
```

E, bem, o `rendered2` imprimiu o que eu precisava. Portanto a correção era
primeiro passar o Liquid e só depois passar o markdown, a ordem contrária do
que eu estava fazendo.

# Escrevendo o post

Pois bem, para escrever esse post seria muito proveitoso se eu ainda tivesse a
versão problemática, né? Para isso, criei o bloco `verbatim_etc2` justamente
com a ordem invertida, assim eu poderia escrever:

```liquid
{%- raw -%}
{% verbatim_etc2 liquid %}
{% endraw %}
{{ "%7B%25 raw %25%7D" | url_decode }}
{%- raw -%}
{{ page.url | slufigy }}
{% endraw %}
{{ "%7B%25 endraw %25%7D" | url_decode }}
{%- raw -%}
{% endverbatim_etc2 %}
{% endraw %}
```

Fingindo usar o `verbatim_etc` no texto.

E sobre como escrever o uso do `verbatim_etc`? Bem, foi bem tedioso, mas não
podia chamar o `verbatim_etc` para mostrar o código do `verbatim_etc` para
depois renderizar por completo, então precisei escrever a moda clássica, tal
qual fiz no post do linkando post com arquivos: escrevendo na mão o código
devidamente escapado (com escapes de `raw`), para então colocar sem os escapes
logo abaixo
