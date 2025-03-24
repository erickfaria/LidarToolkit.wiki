# Recursos

O LidarToolkit fornece um conjunto abrangente de recursos para trabalhar com dados LiDAR. Esta página detalha as principais capacidades do toolkit.

## Carregamento e Exploração de Dados

### Formatos de Arquivo
- **Formatos suportados**: LAS (1.0-1.4), LAZ (LAS comprimido)
- **Processamento em lote**: Carregar e processar múltiplos arquivos
- **Subdivisão**: Extrair regiões de interesse por limites ou polígono

### Inspeção de Dados
- **Atributos de pontos**: Acessar e analisar atributos LAS padrão (coordenadas, intensidade, classificação, etc.)
- **Metadados**: Extrair e exibir metadados de arquivo e informações de cabeçalho
- **Estatísticas**: Calcular estatísticas básicas para atributos de pontos
- **Densidade de pontos**: Analisar e visualizar variações de densidade de pontos

![Visualização de Densidade de Pontos](https://github.com/erickfaria/LidarToolkit/raw/main/images/hexbinviewLidar.png)

## Visualização Avançada

### Visualização 2D
- **Mapas de densidade em vista superior**: Mapas de calor da distribuição de pontos
- **Mapeamento de atributos**: Visualização codificada por cores de atributos de pontos
- **Visualizações de classificação**: Separação visual de solo, vegetação, edifícios, etc.
- **Seções transversais**: Gerar e visualizar perfis verticais

### Visualização 3D
- **Visualizador interativo de nuvem de pontos**: Navegação 3D completa com Open3D
- **Codificação de cores por atributo**: Visualize elevação, intensidade, classificação, etc.
- **Mapas de cores personalizados**: Aplique mapas de cores especializados para diferentes análises
- **Controle de tamanho de ponto**: Ajuste a renderização de pontos para visualização ideal
- **Capturas de tela**: Salve imagens de alta qualidade das visualizações

![Visualização 3D](https://github.com/erickfaria/LidarToolkit/raw/main/images/3DVisualization.png)

## Processamento de Nuvem de Pontos

### Filtragem
- **Remoção de outliers estatísticos**: Limpe ruídos e pontos isolados
- **Filtragem por classificação**: Selecione pontos por classificação (solo, vegetação, etc.)
- **Filtragem por intensidade**: Filtre com base na intensidade de retorno
- **Filtragem espacial**: Extraia pontos dentro de ROIs (caixa delimitadora, polígono)
- **Densificação progressiva**: Reduza a densidade de pontos preservando características

### Transformação
- **Conversão de sistema de coordenadas**: Transforme entre sistemas de referência de coordenadas
- **Normalização**: Normalize alturas de pontos em relação ao solo
- **Subamostragem**: Reduza a densidade de pontos com vários métodos (grade voxel, aleatório, etc.)

## Geração de MDT (Modelo Digital de Terreno)

### Extração de Solo
- **Extração automática de pontos de solo**: Identifique pontos de solo em dados não classificados
- **Refinamento de classificação**: Melhore a classificação de solo existente

### Métodos de Interpolação
- **Ponderação pelo Inverso da Distância (IDW)**: Interpolação rápida com ponderação de distância
- **Rede Irregular Triangulada (TIN)**: Representação precisa do terreno
- **Krigagem**: Interpolação geoestatística para predição ótima
- **Vizinho Natural**: Interpolação suave preservando características locais
- **Controle de resolução**: Personalize a resolução de saída do MDT

![Exemplo de MDT](https://github.com/erickfaria/LidarToolkit/raw/main/images/mdtInetrpolation.png)

### Pós-processamento
- **Preenchimento de vazios**: Preencha lacunas de dados com interpolação inteligente
- **Suavização**: Remova ruído preservando características do terreno
- **Condicionamento hidrológico**: Garanta padrões de drenagem adequados

## Análise de Terreno

### Métricas de Superfície
- **Declividade**: Calcule a inclinação do terreno em graus ou porcentagem
- **Aspecto**: Determine a direção/orientação da inclinação
- **Sombreamento do relevo**: Crie representações sombreadas do relevo com iluminação personalizável
- **Curvatura**: Analise a curvatura de perfil e planiforma
- **Rugosidade**: Quantifique a irregularidade do terreno em diferentes escalas

![Análise de Terreno](https://github.com/erickfaria/LidarToolkit/raw/main/images/terrain_analysis.png)

### Extração de Características
- **Geração de contornos**: Crie contornos de elevação com intervalos personalizáveis
- **Delimitação de bacias hidrográficas**: Identifique bacias de drenagem e redes de fluxo
- **Detecção de cristas e vales**: Extraia características significativas do terreno
- **Detecção de mudanças**: Compare múltiplos MDTs para identificar mudanças ao longo do tempo

## Exportação de Dados

### Formatos Raster
- **GeoTIFF**: Formato raster georreferenciado padrão da indústria
- **ASCII Grid**: Formato raster baseado em texto simples
- **PNG/JPEG**: Exportação de imagem com arquivos de mundo opcionais

### Exportação Vetorial
- **Shapefile de contornos**: Exporte contornos como feições vetoriais
- **Nuvem de pontos XYZ**: Exportação de dados de pontos simplificada
- **GeoJSON**: Formato vetorial amigável para web

### Exportação de Visualização
- **Mapas estáticos**: Composição de mapas de alta resolução
- **Modelos 3D**: Exportação para uso em software 3D externo
- **Visualizações web interativas**: Visualização baseada em HTML para compartilhamento

## Processamento em Lote

- **Automação de processamento**: Script para tarefas repetitivas
- **Processamento paralelo**: Utilize múltiplos núcleos para processamento mais rápido
- **Registro e relatórios**: Acompanhe etapas de processamento e resultados

## Integração

- **Integração com QGIS**: Ferramentas compatíveis com o framework de processamento do QGIS
- **Ecossistema Python**: Integração perfeita com numpy, pandas e outras bibliotecas científicas Python
- **Acesso à API**: Acesse programaticamente todas as funções do toolkit