# MauiAppTempoAgora

Aplicativo desenvolvido em **.NET MAUI** para a disciplina de Programação para Dispositivos Móveis II da FATEC Jahu. Consulta a previsão do tempo de uma cidade usando a API do **OpenWeatherMap**, obtém a localização atual do usuário via **Geolocalização/Geocoding** e exibe um mapa de vento embutido (Windy) através de **WebView**.

## Funcionamento do App

A tela principal possui:

- Botão **"Obter Minha Localização"**: utiliza `Geolocation.Default.GetLocationAsync` para obter latitude/longitude do dispositivo. Em seguida, o método `GetCidade` usa `Geocoding.Default.GetPlacemarksAsync` (geocodificação reversa) para converter as coordenadas em nome de cidade (`Locality`, `SubAdminArea` ou `FeatureName`), preenchendo automaticamente o campo de busca.
- Campo de texto **"Qual cidade?"** + botão **"Pesquisar"**: envia o nome da cidade para a classe `DataService`, que faz uma requisição HTTP à API do OpenWeatherMap (`HttpClient` + `JObject` do Newtonsoft.Json) e retorna um objeto `Tempo` com latitude, longitude, temperaturas (atual, mínima, máxima, sensação térmica), descrição, ícone, horário de nascer/pôr do sol e visibilidade.
- Os dados retornados são exibidos em um `Label`, o ícone do clima é carregado dinamicamente em um `Image` (via URL do OpenWeatherMap), e um `WebView` exibe um mapa interativo de vento (Windy) centrado nas coordenadas da cidade pesquisada.
- Tratamento de erros específico para problemas de geolocalização: dispositivo não suportado (`FeatureNotSupportedException`), localização desabilitada (`FeatureNotEnabledException`) e permissão negada (`PermissionException`).

## Conteúdos novos aprendidos

- Consumo de **API REST externa** usando `HttpClient` (requisições assíncronas com `GetAsync`).
- Manipulação de **JSON** com `Newtonsoft.Json.Linq.JObject`, navegando em estruturas aninhadas e convertendo tipos (`(double)`, `(int)`, `(string)`).
- Conversão de **timestamps Unix** para `DateTime` local usando `DateTimeOffset.FromUnixTimeSeconds`.
- **Geolocalização** com `Geolocation.Default.GetLocationAsync`, incluindo configuração de precisão (`GeolocationAccuracy`) e timeout (`GeolocationRequest`).
- **Geocoding reverso** com `Geocoding.Default.GetPlacemarksAsync`, convertendo coordenadas em endereço/cidade (`Placemark`).
- Configuração de **permissões de localização** no `AndroidManifest.xml` (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, etc.) e tratamento das exceções específicas do MAUI Essentials relacionadas a permissões e disponibilidade de recursos do dispositivo.
- Uso de **WebView** para exibir conteúdo web externo (mapa interativo) embutido no app, montando dinamicamente a URL com parâmetros (latitude/longitude).
- Separação de responsabilidades com uma camada de **Services** (`DataService`) isolando o acesso a dados externos do código de interface.
- Carregamento de imagens a partir de **URL remota** diretamente no controle `Image.Source`.

## Tecnologias

- .NET 10 (MAUI)
- C# / XAML
- Newtonsoft.Json
- OpenWeatherMap API
- Windy Embed (mapa de vento)
- Plataformas suportadas: Android, iOS, MacCatalyst, Windows

## Como executar

1. Clone o repositório.
2. Abra o arquivo de solução (`.slnx`/`.sln`) no Visual Studio 2022 (ou superior) com a workload **.NET Multi-platform App UI** instalada.
3. Selecione o destino de execução (recomendado: Android, para testar geolocalização).
4. Pressione **F5** ou clique em **Run** para compilar e executar o app.
5. Conceda as permissões de localização solicitadas pelo dispositivo/emulador ao usar o botão "Obter Minha Localização".

> **Observação:** o app utiliza uma chave de API do OpenWeatherMap embutida no código (`DataService.cs`) para fins didáticos. Para uso prolongado, recomenda-se gerar uma chave própria em [openweathermap.org](https://openweathermap.org/api).
