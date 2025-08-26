# Guia de Contribuição

Obrigado por considerar contribuir para o Password Generator! Este documento fornece diretrizes para contribuições.

## 🚀 Como Contribuir

### 1. Configuração do Ambiente

1. **Fork o repositório**

   ```bash
   git clone https://github.com/seu-usuario/password-generator.git
   cd password-generator
   ```

2. **Instale as dependências**

   ```bash
   flutter pub get
   ```

3. **Execute os testes**

   ```bash
   flutter test
   ```

4. **Verifique a qualidade do código**
   ```bash
   flutter analyze
   ```

### 2. Fluxo de Trabalho

1. **Crie uma branch para sua feature**

   ```bash
   git checkout -b feature/nome-da-feature
   ```

2. **Faça suas alterações**

   - Siga as convenções de código
   - Adicione testes quando apropriado
   - Atualize a documentação

3. **Commit suas mudanças**

   ```bash
   git add .
   git commit -m "feat: adiciona nova funcionalidade"
   ```

4. **Push para sua branch**

   ```bash
   git push origin feature/nome-da-feature
   ```

5. **Abra um Pull Request**

### 3. Convenções de Commit

Usamos [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Documentação
- `style:` Formatação de código
- `refactor:` Refatoração de código
- `test:` Adição ou correção de testes
- `chore:` Tarefas de manutenção

### 4. Padrões de Código

#### Dart/Flutter

- Use `prefer_const_constructors`
- Prefira `final` sobre `var`
- Use aspas simples para strings
- Documente funções públicas com `///`

#### Estrutura de Arquivos

```
lib/
├── screens/          # Telas da aplicação
├── services/         # Lógica de negócio
├── widgets/          # Widgets reutilizáveis
├── utils/            # Utilitários e helpers
└── models/           # Modelos de dados
```

#### Nomenclatura

- **Arquivos**: `snake_case.dart`
- **Classes**: `PascalCase`
- **Variáveis/Funções**: `camelCase`
- **Constantes**: `SCREAMING_SNAKE_CASE`

### 5. Testes

- Escreva testes para novas funcionalidades
- Mantenha cobertura de testes acima de 80%
- Use `flutter test --coverage` para verificar cobertura

### 6. Documentação

- Atualize o README.md quando necessário
- Documente APIs públicas
- Adicione comentários para lógica complexa
- Atualize o CHANGELOG.md para mudanças significativas

### 7. Pull Request

#### Checklist antes de submeter:

- [ ] Código segue os padrões do projeto
- [ ] Testes passam
- [ ] Análise estática não mostra erros
- [ ] Documentação foi atualizada
- [ ] CHANGELOG foi atualizado (se aplicável)

#### Template do PR:

```markdown
## Descrição

Breve descrição das mudanças

## Tipo de Mudança

- [ ] Bug fix
- [ ] Nova funcionalidade
- [ ] Breaking change
- [ ] Documentação

## Testes

- [ ] Testes unitários passam
- [ ] Testes de integração passam
- [ ] Testado manualmente

## Screenshots (se aplicável)

Adicione screenshots aqui

## Checklist

- [ ] Código segue os padrões do projeto
- [ ] Self-review foi feito
- [ ] Comentários foram adicionados onde necessário
```

### 8. Revisão de Código

- Todos os PRs precisam de aprovação
- Mantenha discussões construtivas
- Use sugestões quando apropriado
- Resolva conflitos antes de merge

### 9. Reportando Bugs

Use o template de issue:

```markdown
**Descrição do Bug**
Descrição clara e concisa do bug

**Passos para Reproduzir**

1. Vá para '...'
2. Clique em '...'
3. Role para baixo até '...'
4. Veja o erro

**Comportamento Esperado**
Descrição do que deveria acontecer

**Screenshots**
Se aplicável, adicione screenshots

**Ambiente:**

- OS: [ex: iOS, Android, Windows, macOS, Linux]
- Versão do Flutter: [ex: 3.9.0]
- Versão do Dart: [ex: 3.0.0]
- Dispositivo: [ex: iPhone 6, Samsung Galaxy S21]

**Informações Adicionais**
Qualquer contexto adicional sobre o problema
```

### 10. Sugestões de Features

Use o template de feature request:

```markdown
**Problema que a feature resolve**
Descrição clara e concisa do problema

**Descrição da Solução**
Descrição clara e concisa da solução desejada

**Alternativas Consideradas**
Descrição de alternativas consideradas

**Contexto Adicional**
Qualquer contexto adicional, screenshots, etc.
```

## 🎯 Áreas para Contribuição

### Prioridade Alta

- [ ] Testes automatizados
- [ ] Documentação da API
- [ ] Melhorias de acessibilidade

### Prioridade Média

- [ ] Novos algoritmos de hash
- [ ] Temas personalizáveis
- [ ] Exportação de dados

### Prioridade Baixa

- [ ] Traduções
- [ ] Widgets personalizados
- [ ] Animações

## 📞 Suporte

- **Issues**: Use o sistema de issues do GitHub
- **Discussões**: Use as GitHub Discussions
- **Email**: [seu-email@exemplo.com]

## 🏆 Reconhecimento

Contribuidores serão listados no README.md e receberão crédito apropriado.

---

Obrigado por contribuir para tornar o Password Generator melhor! 🎉
