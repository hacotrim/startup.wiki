# Notas pessoais: curso Computer Science 101
Finalizado módulo 1 em 19/02/2017.
- aplicações para a programação em computadores: década de 40 e 50 imaginava-se que os computadores só poderiam ser utilizados para cálculos matemáticos e computação científica. Uma oficial da marinha vislumbrou o uso em outras áreas. Antes disso, no século XIX, outra mulher havia mencionado o uso de "máquinas" para fins diversos.
- linguagem Python: a ambiguidade das linguagens de comunicação impede o uso, por exemplo, do inglês ou mandarim para programação de computadores. Exemplo do biweekly com dois significados no dicionário é muito ilustrativo.
- comando print para escrever valores na tela: inicialmente com números e operações básicas.
- criadores do Fortan e Cobol tiveram grande influência nas linguagens de programação mais modernas.
- expression: o resultado de uma expressão pode ser atribuído a outra variável. 
- string: operações com string e como obter partes de um string, opção text[:], text[:-2] e text[-3:]
- comando find aplicado a string: text.find('hoo', start_find), onde start_find é um número indicando o início da busca no string.
- comando str(number): transforma number em um string.

Finalizado modulo 2 em 21/02/2017.
Exemplo ruim de procedure:
def find_last2(search, target):
    find = search.find(target)
    last = find
    if find == -1:
        return -1
    while find > -1:
        last = find
        find = search.find(target,find+1)
    return last
    
Bom exemplo de procedure:
def find_last(s,t):
    last_pos = -1
    while True:
        pos = s.find(t, last_pos+1)
        if pos == -1:
            return last_pos
        last_pos = pos
