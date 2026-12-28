# Gimbal de 3 eixos para celular

Peças para impressão 3D de um gimbal que prende o celular na ponta de um suporte articulado e gira em yaw, pitch e roll. Esta é a versão montada nos vídeos: MG996R direto no eixo do yaw e SG90 no pitch e no roll.

![Gimbal em quatro vistas](imagens/gimbal.png)

## Baixar

- [Todos os STLs em um ZIP](gimbal-stl.zip?raw=true)
- [STLs separados](stl)
- 3MF com todas as peças: [gimbal](3mf/gimbal.3mf?raw=true) e [gabinete do ESP32-S3](3mf/gabinete-esp32s3.3mf?raw=true)
- [Lista de peças (BOM)](BOM.md) e [planilha](BOM.csv)
- [Vídeo de como montar, em 24 passos](montagem-passo-a-passo.mp4?raw=true) (5 min, 10 MB; baixe para assistir, porque o GitHub não o reproduz na página)

## Meça antes de imprimir

Cópias do mesmo servo variam. As peças foram feitas para estas medidas:

| Peça | Medida |
|---|---|
| SG90 | caixa com 23,7 mm de altura |
| MG996R | caixa com 20 mm de largura |
| MG996R | 15,5 mm da face das abas até a face de fora da peça de duas pontas |
| Peça de duas pontas do MG996R | 11,24 mm de largura |
| Pino do braço do suporte | 6 mm de diâmetro |
| Haste do holder do celular | 7 mm de diâmetro |

## Impressão

ABS, sem suportes. Os STLs estão em milímetros e já na posição de impressão. Imprima um de cada.

Os 3MF trazem as mesmas peças, já com o número de paredes e o preenchimento sugeridos para cada uma. Confira se o seu fatiador leu esses valores.

| Arquivo | Peça |
|---|---|
| [01_corpo_do_yaw.stl](stl/01_corpo_do_yaw.stl) | Corpo do yaw |
| [02_cabeca_do_yaw.stl](stl/02_cabeca_do_yaw.stl) | Cabeça do yaw |
| [03_tampa_da_cabeca.stl](stl/03_tampa_da_cabeca.stl) | Tampa da cabeça, que prende o pino do braço |
| [04_cubo_do_yaw.stl](stl/04_cubo_do_yaw.stl) | Cubo do yaw |
| [05_anel_do_rolamento.stl](stl/05_anel_do_rolamento.stl) | Anel do rolamento |
| [06_carro.stl](stl/06_carro.stl) | Carro, com o suporte do servo do pitch |
| [07_garfo.stl](stl/07_garfo.stl) | Garfo |
| [08_quadro_do_pitch.stl](stl/08_quadro_do_pitch.stl) | Quadro do pitch, com o suporte do servo do roll |
| [09_braco_do_pitch.stl](stl/09_braco_do_pitch.stl) | Braço do servo do pitch |
| [10_biela_do_pitch.stl](stl/10_biela_do_pitch.stl) | Biela do pitch |
| [11_braco_do_roll.stl](stl/11_braco_do_roll.stl) | Braço do servo do roll |
| [12_biela_do_roll.stl](stl/12_biela_do_roll.stl) | Biela do roll |
| [13_alavanca_do_roll.stl](stl/13_alavanca_do_roll.stl) | Alavanca do roll |
| [14_garra_da_haste.stl](stl/14_garra_da_haste.stl) | Garra da haste do holder |
| [15_tampa_da_garra.stl](stl/15_tampa_da_garra.stl) | Tampa da garra |

## Montagem

O [vídeo de montagem](montagem-passo-a-passo.mp4?raw=true) mostra os 24 passos. Em cada um aparecem o número do STL, os parafusos e a ferramenta. Os números são os mesmos dos arquivos da tabela acima.

### Ferramentas

- Chave hexagonal de 2,5 mm, para os M3 de cabeça cilíndrica
- Chave hexagonal de 2 mm, para os M3 × 8 de cabeça escareada
- Chave hexagonal de 1,5 mm, para os M2
- Chave Phillips pequena, para os parafusos dos SG90
- Ferro de solda, para os insertos
- Alicate de bico, para segurar as porcas
- Broca de 2,2 mm e um alicate de corte, para a peça de duas pontas do MG996R

### Pontos de atenção

- Coloque os insertos de latão com o ferro de solda a uns 230 °C, sem apertar com força.
- Centralize os três servos antes de encaixar os braços e o cubo.
- Corte a peça de duas pontas do MG996R no meio do segundo furo de cada lado, contando do centro. Ela fica com uns 21,7 mm. Abra os dois primeiros furos com broca de 2,2 mm.
- Trave a esfera do holder com a porca dele.
- As bielas precisam girar soltas: não aperte os parafusos delas até o fim.
- O yaw não tem batente. Deixe folga nos fios para 60° de giro para cada lado.
- Teste primeiro sem o celular.

## Gabinete do ESP32-S3

![Gabinete do ESP32-S3](imagens/gabinete-esp32s3.png)

Caixa opcional para a placa, presa em haste de 18 a 32 mm. O encaixe foi desenhado por medidas da placa mais comum, então compare com a sua antes de imprimir. O espaço da placa ULN2003, que aparece na imagem, fica vazio nesta versão.

| Arquivo | Peça |
|---|---|
| [caixa.stl](stl/gabinete-esp32s3/caixa.stl) | Caixa |
| [tampa.stl](stl/gabinete-esp32s3/tampa.stl) | Tampa |
| [garra.stl](stl/gabinete-esp32s3/garra.stl) | Garra que prende a caixa na haste do suporte |

## Licença

© 2026 Allan Roberto (Banzeiro Tech). Os arquivos deste repositório estão sob a licença [Creative Commons Atribuição-NãoComercial 4.0 Internacional (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.pt-br).

Você pode imprimir, compartilhar e modificar as peças, desde que dê crédito, com o link deste repositório, e indique o que mudou. Não pode usá-las para fins comerciais. O texto completo está em [LICENSE](../LICENSE).
