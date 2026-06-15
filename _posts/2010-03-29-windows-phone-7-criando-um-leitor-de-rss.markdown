---
layout: post
title: Windows Phone 7 - Criando um leitor de RSS
wordpress_id: 773
wordpress_url: http://viniciusquaiato.com/blog/?p=773
categories:
- Visual Studio 2010
- Silverlight
- Windows Phone 7
- WP7
- C#
- Novidades
- Silverlight 4
tags:
- title: Windows Phone 7
  slug: windows-phone-7
  autoslug: windows-phone-7
---


Fala galera! Vamos criar agora nossa primeira aplicação em [Windows Phone 7](http://www.windowsphone7series.com/).Faremos um simples leitor de RSS exibindo as novidades no emulador do Windows Phone 7.Se você ainda não instalou o que é necessário, veja este post: [Preparando o ambiente para desenvolver para Windows Phone 7](http://viniciusquaiato.com/blog/windows-phone-7-preparando-ambiente-para-desenvolver/).Vamos lá o resultado final do nosso aplicativo será este:

[![Windows Phone 7 - Feed Reader](/images_posts/Final-155x300.jpg "Windows Phone 7 - Feed Reader")](/images_posts/Final.jpg)



Vamos começar criando uma aplicação para Windows Phone 7 no [Visual Studio 2010 Express](http://developer.windowsphone.com/windows-phone-7-series/):

[![Criando projeto para Windows Phone 7](/images_posts/Criando-projeto-300x190.jpg "Criando projeto para Windows Phone 7")](/images_posts/Criando-projeto.jpg)

Nossa tela será a tela do Windows Phone 7. Vamos então abrir o código XAML e substituir todo código por este:
{% highlight xml %}
<phoneNavigation:PhoneApplicationPage
    x:Class="PrimeiroWP7App.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:phoneNavigation="clr-namespace:Microsoft.Phone.Controls;assembly=Microsoft.Phone.Controls.Navigation"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    d:DesignWidth="480"
    d:DesignHeight="800"
    FontFamily="{StaticResource PhoneFontFamilyNormal}"
    FontSize="{StaticResource PhoneFontSizeNormal}"
    Foreground="{StaticResource PhoneForegroundBrush}">

    <Grid x:Name="LayoutRoot" Background="{StaticResource PhoneBackgroundBrush}">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="*" />
        </Grid.RowDefinitions>

        <Grid x:Name="TitleGrid" Grid.Row="0">
            <StackPanel>
                <Border Background="#ffcc00">
                    <TextBlock
                        x:Name="textBlockPageTitle"
                        Foreground="Black"
                        Margin="5"
                        Text="Vinicius Quaiato Feed Reader"
                        Style="{StaticResource PhoneTextPageTitle1Style}"
                        FontFamily="Verdana" />
                </Border>
                <TextBlock
                    x:Name="textBlockListTitle"
                    Margin="0,-10"
                    Text="Feed for:"
                    Style="{StaticResource PhoneTextPageTitle2Style}"
                    FontSize="60"
                    FontFamily="Calibri" />
                <Border Margin="0 0 0 10" CornerRadius="10" Background="#ffcc00">
                    <StackPanel Orientation="Horizontal">
                        <TextBox x:Name="txtUrl" Width="360" Background="#fff" Foreground="#000" FontSize="22" />
                        <Button Content="Read" Foreground="Black" Click="Button_Click" BorderThickness="1" BorderBrush="Black" />
                    </StackPanel>
                </Border>
            </StackPanel>
        </Grid>

        <Grid x:Name="Feeds" Grid.Row="1">
            <StackPanel HorizontalAlignment="Left">
                <TextBlock FontSize="30" Foreground="Chartreuse">Items</TextBlock>
                <ListBox Height="521" Margin="0,10,0,0" Name="listBox1" VerticalAlignment="Top" Width="476">
                    <ListBox.ItemTemplate>
                        <DataTemplate>
                            <StackPanel Orientation="Vertical" Height="150" Width="476">
                                <TextBlock Text="{Binding Title}" TextWrapping="Wrap" Foreground="#FFC8AB14" FontSize="22" />
                                <TextBlock Text="{Binding Resumo}" TextWrapping="Wrap" FontSize="18" />
                            </StackPanel>
                        </DataTemplate>
                    </ListBox.ItemTemplate>
                </ListBox>
            </StackPanel>
        </Grid>
    </Grid>
</phoneNavigation:PhoneApplicationPage>
{% endhighlight %}
Eu não sou especialista em XAML, nem de longe, então talvez eu esteja cometendo alguns erros e algumas "gafes", sintam-se à vontade para me corrigir.O código acima não tem nada específico. Não vou detalhar pois não é o escopo deste post explicar como trabalhar com XAML. Talvez a única diferença esteja na **_linha 1_** onde é criada uma phoneNavigation:PhoneApplicationPage. Como o Visual Studio cria isso automaticamente, não vamos nos preocupar.Agora vamos para o código C#, presisone F7 para ir para o codebehinde, e então digite o seguinte código:
{% highlight csharp %}

public partial class MainPage : PhoneApplicationPage {
    public MainPage() {
        InitializeComponent();
        SupportedOrientations = SupportedPageOrientation.Portrait | SupportedPageOrientation.Landscape;
    }

    private void Button_Click(object sender, RoutedEventArgs e) {
        var uri = new Uri(
            this.txtUrl.Text == string.Empty ?
            @"http://viniciusquaiato.com/blog/rss" :
            this.txtUrl.Text);

        WebClient client = new WebClient();
        client.DownloadStringCompleted += new DownloadStringCompletedEventHandler(client_DownloadStringCompleted);
        client.DownloadStringAsync(uri);
    }

    void client_DownloadStringCompleted(object sender, DownloadStringCompletedEventArgs e) {
        if(e.Error == null) {
            var xml = XElement.Parse(e.Result);
            var feedItems = from item in xml.Descendants("channel").Descendants("item")
                            select new FeedItem {
                                Title = item.Element("title").Value,
                                Resumo = item.Element("description").Value
                            };

            this.listBox1.ItemsSource = feedItems.ToList();
        }
    }
}


public class FeedItem{

public string Title { get;
    set;
    }

public string Resumo { get;
    set;
    }
}

{% endhighlight %}
Na listagem acima também não existe nenhum código específico do Windows Phone 7. É exatamente o mesmo código que você usaria para qualquer outra aplicação Silverlight. Tudo que fazemos é uma requisição para a url informada e então utilizando o LinqToXml selecionamos os itens do feed e fazemos o bind no nosso listbox.Criei uma classe auxiliar para trabalhar com essas informações, contendo apenas 2 propriedades.É isso! É realmente simples trabalhar com o Windows Phone 7. Exatamente o mesmo Silverlight que você executa no browser é o Silverlight que você executa no dispositivo.Agora basta pressionar F5 e aguardar o emulador do dispositivo inicializar.digite uma URL válida que retorne um RSS e então os dados serão exibidos.Se você possuir uma tela touchscreen poderá tocar na tela do emulador, como se estivesse realmente utilizando o dispositivo. É um nível de experiência bem rica e interativa.A solução completa pode ser baixada [aqui](http://viniciusquaiato.com/files/codesamples/WindowsPhone7/RSSWindowsPhone7.zip).Qualquer dúvida estou às ordens pessoal. Já estou montando mais projetos e posts sobre o Windows Phone 7 e possivelmente montarei um screencast para mostrar alguma coisa.

Att,
Vinicius Quaiato.
