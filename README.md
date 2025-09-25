Pokedex Maven - Consumidor PokéAPI (Loop Interativo)
Este projeto executa em loop infinito no modo interativo e só encerra quando o usuário digitar 'exit'.

Como executar no terminal (recomendado):

mvn clean package
java -jar target/pokedex-1.0-SNAPSHOT-jar-with-dependencies.jar
Na execução, digite o nome do Pokémon e pressione Enter. Para sair, digite 'exit'.

O programa mostra:

Nome (capitalizado)
Altura
Peso
Categoria principal (primeiro tipo, traduzido para português)
Categoria(s) (todos os tipos, traduzidos)
