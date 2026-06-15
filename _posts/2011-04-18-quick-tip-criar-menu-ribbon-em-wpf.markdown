--- 
layout: post
title: "Quick Tip: Criar menu Ribbon em WPF"
wordpress_id: 3316
wordpress_url: http://viniciusquaiato.com/blog/?p=3316
categories: 
- title: .NET
  slug: dotnet
  autoslug: .net
tags: 
- title: Wpf
  slug: wpf
  autoslug: wpf
---
Fala galera, essa dica é bem rápida(talvez eu detalhe mais depois). Estou trabalhando em uma aplicação [WPF](http://windowsclient.net/wpf/default.aspx) e precisei criar um menu e optei por utilizar [Ribbon](http://en.wikipedia.org/wiki/Ribbon_(computing)).# Microsoft Ribbon for WPF
A Microsoft disponibiliza uma biblioteca para criação de Ribbons no WPF - Microsoft Ribbon for WPF - e a mesma pode ser baixada [aqui](http://www.microsoft.com/downloads/en/details.aspx?FamilyID=2bfc3187-74aa-4154-a670-76ef8bc2a0b4&displaylang=en).O código fonte também pode ser obtido no mesmo link.# Criando um menu Ribbon em WPF


Vamos criar então uma aplicação utilizando o template de projeto do Visual Studio adicionado pela instalação da biblioteca, como mostra abaixo:

[![Template de Aplicacao Ribbon em WPF](/images_posts/Template-de-Aplicacao-Ribbon-em-WPF-300x182.png "Template de Aplicacao Ribbon em WPF")](/images_posts/Template-de-Aplicacao-Ribbon-em-WPF.png)



Feito isso teremos um projeto WPF criado com uma janela já preparada para acessar a biblioteca de Ribbons. Além disso essa janela já possui um menu criado com alguns botões desta forma fica bastante simples ver como manipular o menu, adicionar e remover opções:

[![Janela WPF Ribbon criada no Visual Studio](/images_posts/Janela-WPF-Ribbon-criada-no-Visual-Studio-300x239.png "Janela WPF Ribbon criada no Visual Studio")](/images_posts/Janela-WPF-Ribbon-criada-no-Visual-Studio.png)



O código do Ribbon criado é bastante simples e intuitivo, segue abaixo:
{% highlight xml %}
<ribbon:Ribbon>
    <ribbon:RibbonTab>
        <ribbon:RibbonGroup>
            <ribbon:RibbonButton x:Name="Button1" LargeImageSource="Images\LargeIcon.png" Label="Button1" />
            <ribbon:RibbonButton x:Name="Button2" SmallImageSource="Images\SmallIcon.png" Label="Button2" />
            <ribbon:RibbonButton x:Name="Button3" SmallImageSource="Images\SmallIcon.png" Label="Button3" />
            <ribbon:RibbonButton x:Name="Button4" SmallImageSource="Images\SmallIcon.png" Label="Button4" />
        </ribbon:RibbonGroup>
    </ribbon:RibbonTab>
</ribbon:Ribbon>
{% endhighlight %}
Vejam que dentro de um Ribbon é criado uma RibbonTab e dentor dela são criados grupos com botões. É batsante simples.É isso aê galera, tá aí a dica :DAh, a aplicação rodando:

[![Aplicacao WPF com Ribbon](/images_posts/Aplicacao-WPF-com-Ribbon-300x225.png "Aplicacao WPF com Ribbon")](/images_posts/Aplicacao-WPF-com-Ribbon.png)

Abraços,Vinicius Quaiato.
