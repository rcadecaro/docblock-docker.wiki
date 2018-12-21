O container hello-world que você executou no passo anterior é um exemplo de um container que executa e sai depois da emissão de uma mensagem de teste. Os containers podem ser muito mais úteis do que isso e podem ser interativos. Afinal, eles são semelhantes às máquinas virtuais, apenas mais fáceis de usar.

Como um exemplo, vamos executar um container usando a versão mais recente do ubuntu. A combinação das chaves -i e -t dá a você um acesso a um shell interativo dentro do container:

```
docker run -it ubuntu
```

Seu prompt de comando deve mudar para refletir o fato de que você agora está trabalhando dentro do container e deve assumir essa forma:
```
Output
root@d9b100f2f636:/#
```
Observe o id do container no prompt de comando. Nesse exemplo, ele é d9b100f2f636. Você precisará do ID do container posteriormente para identificar o container quando quiser removê-lo.

Agora você pode executar qualquer comando dento do container. Por exemplo, vamos atualizar o banco de dados de pacotes dentro do container. Você não precisa prefixar quaisquer comandos com sudo porque você está operando dentro do container como usuário root:
```
apt update
A seguir, instale qualquer aplicação dentro dele. Vamos instalar o Node.js:

apt install nodejs
Isso instala o Node.js no container a partir do repositório oficial do Ubuntu. Quando a instalação terminar, verifique que o Node.js está instalado:

node -v
Você verá o número da versão exibido em seu terminal:

Output
v8.10.0
Quaisquer alterações feitas no container só se aplicam a esse container.

Para sair do container, digite exit no prompt.

A seguir, vamos analisar o gerenciamento dos containers em nosso sistema.