
<!-- README.md is generated from README.Rmd. Please edit that file -->

# X<sub>CO2</sub> E SIF NA AMAZÔNIA LEGAL: UMA ANÁLISE ESPAÇO-TEMPORAL COM APRENDIZADO DE MÁQUINA

## 👩‍🔬 Autores

- **Gabriela Pereira da Cruz**\
  Graduanda em Engenharia Agronômica - FCAV/Unesp\
  Email: <gabriela.p.cruz@unesp.br>

- **Prof. Dr. Alan Rodrigo Panosso**\
  Coorientador — Departamento de Ciências Exatas - FCAV/Unesp\
  Email: <alan.panosso@unesp.br>

## 📁 Etapas do Projeto

### ⬇️ Aquisição dos dados brutos

- **Aquisição e download dos dados brutos** [OCO-2 e
  OCO-3](https://disc.gsfc.nasa.gov):

### 🔗 Links para Download dos dados compilados:

| Dados Processados Para Download |
|:--:|
| [data-set-xco2-amazon.rds](https://drive.google.com/file/d/1DYmiwn7E2QOcy8yiued1pF6Aw9XKoA-z/view?usp=sharing) ⬇️ |
| [data-set-sif.rds](https://drive.google.com/file/d/1Tvy4T2O3YwY9sQwvHnDD3sZWkoqvwZbw/view?usp=sharing) ⬇️ |
| [data-set-sif-amazon.rds](https://drive.google.com/file/d/1Jfkd8566EY9ZCCb8SczEwEfBDB7Pjq3W/view?usp=sharing) ⬇️ |
| [data-set-xco2-anomal.rds](https://drive.google.com/file/d/1an-4L0E7reDeRmEJ69_l1pF6TSD0SVG3/view?usp=sharing) ⬇️ |

Formato dos arquivos:

> .rds (formato nativo do R para carregamento rápido)

> salve os arquivos na pasta `data` do projeto

### 1 🧹 Preparação de dados

[Faxina dos
dados](https://arpanosso.github.io/projeto-cruz-gp/faxina.html)

``` r
library(tidyverse)
library(geobr)
library(sp)
library(sf)
library(rnaturalearth)
library(ggspatial)
```

#### Carregando os polígonos do Brasil

Carregando os polígonos para o Brasil e para a Amazônia Legal

``` r
country_br <- geobr::read_country(showProgress = FALSE, year = 2020)
amazon <- geobr::read_amazon(showProgress = FALSE, year = 2020)
states <- read_state(showProgress = FALSE, year = 2020)
```

Vizualizando o polígono da amazônia legal

``` r
amazon |> 
  ggplot() +
  geom_sf(fill="green4") +
  theme_bw()
```

![](README_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

``` r
# Carregando a base agregada
base_agregada <- read_rds("data-raw/base-agregada.rds")
table(base_agregada$year,base_agregada$month)
#>       
#>           1    2    3    4    5    6    7    8    9   10   11   12
#>   2020 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648
#>   2021 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648
#>   2022 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648
#>   2023 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648
#>   2024 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648 1648
```

## Mapeando XCO2

``` r
amazon |>
   ggplot() +
     geom_sf(aes_string(), color="black",
              size=.05, show.legend = TRUE) +
  theme_minimal() +
  geom_tile(
    data = base_agregada |>
      filter(year == 2020,
             month ==1),
  aes(lon,lat,fill = xco2),
  # color = "red"
  )
```

![](README_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->

``` r
# sf_use_s2(FALSE)

# Camadas de contexto (feitas uma vez só)
# paises <- ne_countries(scale = "medium", returnclass = "sf")
# 
# estados_al <- read_state(year = 2020, showProgress = FALSE) |>
#   st_transform(st_crs(amazon)) |>
#   st_intersection(st_union(amazon))
# 
# meses <- c("Janeiro", "Fevereiro", "Março", "Abril", "Maio", "Junho",
#            "Julho", "Agosto", "Setembro", "Outubro", "Novembro", "Dezembro")
# 
# bb <- st_bbox(amazon)
# 
# # Função genérica
# mapa_var <- function(ano, mes, var, rotulo, paleta = "YlGn", direcao = 1,
#                      limites) {
#   dados <- base_agregada |> filter(year == ano, month == mes)
#   if (nrow(dados) == 0 || all(is.na(dados[[var]]))) return(invisible(NULL))
# 
#   ggplot() +
#     geom_sf(data = paises, fill = "grey97", color = "grey75", linewidth = 0.2) +
#     geom_tile(data = dados, aes(lon, lat, fill = .data[[var]])) +
#     geom_sf(data = estados_al, fill = NA, color = "grey35", linewidth = 0.25) +
#     geom_sf(data = amazon, fill = NA, color = "black", linewidth = 0.6) +
#     scale_fill_distiller(
#       palette = paleta, direction = direcao,
#       limits = limites, oob = scales::squish,
#       na.value = "grey60", name = rotulo
#     ) +
#     coord_sf(xlim = c(bb["xmin"] - 1, bb["xmax"] + 1),
#              ylim = c(bb["ymin"] - 1, bb["ymax"] + 1),
#              expand = FALSE) +
#     annotation_north_arrow(location = "tr",
#                            style = north_arrow_fancy_orienteering,
#                            height = unit(1.2, "cm"), width = unit(1.2, "cm")) +
#     annotation_scale(location = "bl", width_hint = 0.25) +
#     labs(x = "Longitude", y = "Latitude",
#          title = paste(meses[mes], "de", ano)) +
#     theme_bw(base_size = 13) +
#     theme(
#       panel.background  = element_rect(fill = "aliceblue"),
#       panel.grid        = element_line(color = "grey90", linewidth = 0.2),
#       legend.key.height = unit(1.2, "cm"),
#       plot.title        = element_text(face = "bold")
#     )
# }
# 
# # Loop genérico: limites "global" (todos os anos) ou "ano" (um por ano)
# gerar_mapas <- function(var, rotulo, paleta, direcao = 1,
#                         tipo_lim = c("global", "ano"), pasta) {
#   tipo_lim <- match.arg(tipo_lim)
#   dir.create(pasta, recursive = TRUE, showWarnings = FALSE)
# 
#   lim_global <- quantile(base_agregada[[var]], c(0.01, 0.99), na.rm = TRUE)
# 
#   expand_grid(ano = 2020:2024, mes = 1:12) |>
#     pwalk(\(ano, mes) {
#       lim <- if (tipo_lim == "global") lim_global else
#         quantile(base_agregada[[var]][base_agregada$year == ano],
#                  c(0.01, 0.99), na.rm = TRUE)
# 
#       plt <- mapa_var(ano, mes, var, rotulo, paleta, direcao, lim)
#       if (!is.null(plt)) {
#         ggsave(sprintf("%s/%s_%d_%02d.png", pasta, var, ano, mes),
#                plt, width = 8, height = 6, dpi = 300,
#                device = ragg::agg_png)
#       }
#       rm(plt); invisible(gc())
#     })
# }
# 
# # XCO2 (ppm): azul = baixo, vermelho = alto; limites por ano
# gerar_mapas(var = "xco2", rotulo = expression(XCO[2]~(ppm)),
#             paleta = "RdYlBu", direcao = -1,
#             tipo_lim = "ano", pasta = "img/xco2")
# 
# # SIF continua funcionando igual
# gerar_mapas(var = "sif",
#             rotulo = expression(SIF~(W~m^{-2}~sr^{-1}~mu*m^{-1})),
#             paleta = "YlGn", direcao = 1,
#             tipo_lim = "global", pasta = "img/sif")
```

``` r
library(scales) # Necessário para formatar as datas no eixo X

# 1. Agrupamento dos dados
dados_processados <- base_agregada |> 
  group_by(year, month) |> 
  summarise(
    xco2 = mean(xco2, na.rm = TRUE),
    sif  = mean(sif, na.rm = TRUE),
    .groups = "drop"
  ) |> 
  mutate(date = make_date(year, month, 1))

# 2. Descobrir os limites reais para criar a escala perfeita
min_xco2 <- min(dados_processados$xco2, na.rm = TRUE)
max_xco2 <- max(dados_processados$xco2, na.rm = TRUE)
min_sif  <- min(dados_processados$sif, na.rm = TRUE)
max_sif  <- max(dados_processados$sif, na.rm = TRUE)

# Funções matemáticas para transformar e destransformar os dados do SIF
transformar_sif <- function(sif) {
  ((sif - min_sif) / (max_sif - min_sif)) * (max_xco2 - min_xco2) + min_xco2
}

destransformar_sif <- function(xco2_escala) {
  ((xco2_escala - min_xco2) / (max_xco2 - min_xco2)) * (max_sif - min_sif) + min_sif
}

# 3. Gerar o gráfico corrigido
dados_processados |> 
  ggplot(aes(x = date)) +
  # Linha do XCO2 (Eixo Esquerdo)
  geom_line(aes(y = xco2, color = "XCO2"), size = 1.2) +
  # Linha do SIF (Transformada matematicamente para ocupar a mesma amplitude do XCO2)
  geom_line(aes(y = transformar_sif(sif), color = "SIF"), size = 1.2) +
  # Configuração dos Eixos Verticais
  scale_y_continuous(
    name = expression(paste(XCO, " (ppm)")),
    # O eixo secundário faz o caminho inverso para exibir os valores reais do SIF
    sec.axis = sec_axis(trans = destransformar_sif, name = "SIF (Fluorescência)")
  ) +
  # Eixo X das datas ajustado
  scale_x_date(
    date_labels = "%b %Y", 
    date_breaks = "3 months"
  ) +
  # Definição explícita das cores para diferenciar as duas curvas
  scale_color_manual(
    values = c("XCO2" = "#2c3e50", "SIF" = "#27ae60"),
    name = "Variáveis"
  ) +
  theme_minimal(base_size = 12) +
  theme(
    plot.title = element_text(face = "bold", size = 14),
    axis.text.x = element_text(angle = 45, hjust = 1),
    panel.grid.minor = element_blank(),
    legend.position = "top"
  ) +
  labs(
    x = "Período",
    title = expression(paste("Relação Temporal entre ", XCO[2], " e SIF")),
    subtitle = "Variáveis reescalonadas dinamicamente para comparação de tendências",
    caption = "Fonte: Dados da base_agregada"
  )
```

![](README_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

<figure>
<img src="img/sif/sif_animacao.gif" alt="Animação mensal do SIF" />
<figcaption aria-hidden="true">Animação mensal do SIF</figcaption>
</figure>

<figure>
<img src="img/xco2/xco2_animacao.gif" alt="Animação mensal do XCO2" />
<figcaption aria-hidden="true">Animação mensal do XCO2</figcaption>
</figure>
