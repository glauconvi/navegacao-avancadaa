# Atividade Prática - Navegação e UX no React Native (Expo Snack)

Projeto desenvolvido e validado utilizando a plataforma Expo Snack para simulação de fluxos complexos de navegação e boas práticas de UX.

##  Arquitetura de Navegação
O app utiliza uma combinação de Tab Navigation e Stack Navigation:
- **Tab Navigator:** Menu inferior separando as abas `HomeTab` e `ProfileTab`.
- **Stack Navigator:** Aninhado dentro da aba Home, gerenciando o fluxo entre as telas `Home` e `Details`.

##  Estados de UX Tratados
Nenhuma tela fica em branco. O app gerencia nativamente os três estados obrigatórios:
1. **Loading:** Exibido na inicialização da Home simulando busca de dados via `ActivityIndicator`.
2. **Empty:** Estado alternativo na Home caso nenhum dado retorne (ativado via flag no código).
3. **Error:** A tela de Detalhes inicia simulando uma falha de conexão, oferecendo um feedback visual claro e um botão funcional de **"Tentar Novamente"**.

##  Deep Linking
Configurado utilizando a biblioteca `expo-linking`, mapeando rotas dinâmicas:
- Rota mapeada: `details/:id`
- Compatível com o esquema de desenvolvimento do Expo (`exp://...--/details/ID`) e configurado para produção como `meuapp://details/ID`.