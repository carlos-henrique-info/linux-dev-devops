# Pratica 01 -- Linux para Devs e Devops


## Atividade 1:Navegação, Inspeção e Deploy Atômico (Requisito 01 e 03)

### Qual é a diferença entre a saída de um comando ls comum e o comando ls -la? Que tipo de arquivos a flag -a tornou visíveis?

O comando ls comum server para listar de forma simples, mostrando apenas o nome 
dos arquivos e subdiretórios presentes na pasta referênciada, 
quando nenhuma pasta é referênciada ele lista os arquivos da pasta atual. 

Já o comando com a flag -l, lista informações dos itens, como permissões, usuário
dono do arquivo, grupo a qual pertence, tamanho, data de modificação e até 
diferencia arquivo de diretório.

A flag -a torna visível arquivos de configuração ocultos na pasta, como por exemplo
a pasta .git 


### O que o comando ln -s realizou? Por que a criação de links simbólicos para apontar para a versão ativa de uma aplicação (current-api) 
### é uma prática padrão na indústria para atualizações e deploys atômicos (zero downtime)?

O comando ln -s cria um link que aponta para uma pasta, assim quando você referênciar
esse link, estará apontanto para a pasta. Isso é usado para deploys atômicos devido a
agilidade em trocar a pasta em que as versões dos arquivos de sistemas se instalam.
Basta trocar a pasta referênciada pelo link que você atualiza ou volta para os arquivos
da versão anterior.


## Atividade 02: Desafio Prático — Limpeza de Resíduos e Governança (Requisito 01 e 02)

### Elaborar e executar no terminal um comando (ou sequência de comandos) para localizar e remover com segurança todos os arquivos .tmp presentes no projeto;

cd linux-main/app-producao/

ls -a | grep -r .tmp
rm temp_build.tmp
rm backend/temp_debug.tmp
rm logs/cache_antigo.tmp

### Copiar o modelo oficial config/env.template para o local de configuração ativa backend/.env;
 
cp config/env.template backend/.env
copia o arquivo env.template e reescreve como .env na pasta backend

nano config/env.template 
nano backend/.env 
Usei para conferir a copia com o original

### Criar ou ajustar o arquivo .gitignore para assegurar que arquivos temporários (*.tmp), 
### logs de execução (logs/*.log) e o arquivo sensível de credenciais (backend/.env) não sejam incluídos no controle de versão.

nano .gitignore
*.tmp
logs/*.log
backend/.env


## Atividade 03: [Pesquisa Autônoma - Além da Disciplina] Filtros de Tempo e Tamanho no Find (Requisito 03)

### Como você estruturaria um comando find para listar apenas arquivos modificados nos últimos 7 dias dentro do diretório logs/?

find logs/ -type f -mtime -7

a flag '-type f' serve para especificar arquivos na pesquisa.
a flag '-mtime' é usada para indicar tempo, em conjunto com '-7', indica que é menor que 7 dias.

### Qual a diferença técnica essencial entre os parâmetros -mtime -7 e -mtime +7?

A diferênça entre as flags -mtime -7 e -mtime +7 é que com o '-mtime -7' são exibidos arquivos e pastas modificadas há menos de 7 dias; 
Com '-mtime +7' são exibidos arquivos e pastas modificados há mais de 7 dias.

### Como adicionar a flag -size para filtrar apenas arquivos com mais de 10 megabytes?

find logs/ -type f -mtime -7 -size +10M
a flag -size em conjunto com o '+' o '10' e o 'M', indicam arquivos maiores que 10 megabytes. 
Se usarmos '-10G' por exemplo, indicariamos arquivos menores que 10 gigabytes.
