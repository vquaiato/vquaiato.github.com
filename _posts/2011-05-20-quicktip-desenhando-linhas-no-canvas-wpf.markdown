--- 
layout: post
title: "QuickTip: Desenhando linhas no Canvas WPF"
wordpress_id: 3466
wordpress_url: http://viniciusquaiato.com/blog/?p=3466
categories: 
- title: .NET
  slug: dotnet
  autoslug: .net
tags: 
- title: Wpf
  slug: wpf
  autoslug: wpf
---


Fala galera estou trabalhando em um projeto bem diferente do comum, e usando WPF.Neste momento estou precisando desenhar linhas em um [Canvas](http://msdn.microsoft.com/en-us/library/system.windows.controls.canvas.aspx), para gerar um grid(não um grid de dados, mas um tilling ou grid lines). Sabem aqueles papéis quadriculados? Pois bem, quase o mesmo.Estava imaginando que teria que executar fors e desenhar linhas, ou uma porção de quadrados. Que nada! O WPF resolve isso com os pés nas costas.Basta definirmos a propriedade Background do nosso [Canvas](http://msdn.microsoft.com/en-us/library/system.windows.controls.canvas.aspx) para usar um [VisualBrush](http://msdn.microsoft.com/en-us/library/system.windows.media.visualbrush.aspx) com alguma "gambetagem"(retirada do [stackoverflow](http://stackoverflow.com/questions/4209853/canvas-with-transforms-whats-the-best-way-to-draw-a-grid)):
{% highlight xml %}
<Canvas>
    <Canvas.Background>
        <VisualBrush TileMode="Tile" Viewport="0,0,20,20" ViewportUnits="Absolute">
            <VisualBrush.Visual>
                <Grid>
                    <Rectangle Width="1" Height="0.02" Fill="Black" HorizontalAlignment="Left" VerticalAlignment="Top" />
                    <Rectangle Height="1" Width="0.02" Fill="Black" HorizontalAlignment="Left" VerticalAlignment="Top" />
                </Grid>
            </VisualBrush.Visual>
        </VisualBrush>
    </Canvas.Background>
</Canvas>
{% endhighlight %}
O resultado será um canvas mais ou menos assim:

[![WPF Canvas](/images_posts/WPF-Canvas-300x182.png "WPF Canvas")](/images_posts/WPF-Canvas.png)

Ou se preferirem usar um DrawingBrush:
{% highlight xml %}
<Canvas>
    <Canvas.Background>
        <DrawingBrush TileMode="Tile" Viewport="0,0,20,20" ViewportUnits="Absolute">
            <DrawingBrush.Drawing>
                <GeometryDrawing Geometry="M0,0 L0,1 0.03,1 0.03,0.03 1,0.03 1,0 Z" Brush="Black" />
            </DrawingBrush.Drawing>
        </DrawingBrush>
    </Canvas.Background>
</Canvas>
{% endhighlight %}
Se o Canvas for redimensionado, as linhas serão redesenhadas. Muito fácil!

Abraços,
Vinicius Quaiato.
