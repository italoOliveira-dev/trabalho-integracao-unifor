# 🧪 Testes

## 🏗️ Arquitetura de Testes

O projeto segue a estrutura padrão do Spring Boot para testes unitários dos controllers:

```bash
src/
├── main/
│ ├── java/
│ └── resources/
└── test/
├── java/
│ └── com/
│ └── unifor/
│ └── [servico]/
│ └── controller/ # Testes dos controllers
└── resources/
```

## 📍 Localização dos Testes

Os testes unitários estão localizados em:
- `src/test/java/.../controller/` - **Testes dos controllers**

## 🎯 Escopo dos Testes

### ✅ **Testes Implementados**
- **Testes unitários dos controllers** com MockMvc
- Validação de endpoints e responses HTTP
- Mock de serviços dependentes

### 🔷 **Controllers Testados**
- **UsuarioController** - CRUD de usuários
- **AuthController** - Autenticação e login
- **ChamadoController** - Gestão de chamados comunitários

## 🚀 Executando os Testes

```bash
# Executar todos os testes
./gradlew test

# Executar testes de um módulo específico
./gradlew :service-usuario:test
