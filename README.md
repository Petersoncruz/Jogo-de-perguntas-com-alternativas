# Jogo-de-perguntas-com-alternativas
Meu primeiro jogo feito em Python.
def novo_jogo():
    alternativas = []
    alternativas_corretas = 0
    perguntas_num = 1

    for key in perguntas:
        print("------------------------------")
        print(key)
        for i in opções[perguntas_num-1]:
            print(i)
        alternativa = input("Digite (A, B, C, ou D): ")
        alternativa = alternativa.upper()
        alternativas.append(alternativa)

        alternativas_corretas += checar_perguntas(perguntas.get(key),alternativa)
        perguntas_num += 1

    pontuação(alternativas_corretas,alternativas)


def checar_perguntas (perguntas,alternativas):

    if perguntas == alternativas:
        print("CORRETO!")
        return 1
    else:
        print("ERRADO!")
        return 0

def pontuação(alternativas_corretas,alternativas):
    print("----------------------------------")
    print("Resultado")
    print("----------------------------------")

    print("Perguntas: ", end="")
    for i in perguntas:
        print(perguntas.get(i),end=" ")
    print()

    print("Alternativas: ", end="")
    for i in alternativas:
        print(i, end=" ")
    print()

    score = int((alternativas_corretas/len(perguntas))*100)
    print("Seu score é: "+ str(score) + "%")
def jogar_novamente():
    responda = input("Você quer jogar novamente? (Sim ou Não): ")
    responda = responda.upper()
    if responda == "SIM":
        return True
    else:
        return False


perguntas = {"Qual é o maior país do mundo em extensão territorial?: ": "D",
             "Em que ano ocorreu a Proclamação da República no Brasil?:": "C",
             "Qual é o elemento químico representado pelo símbolo O?:": "B",
             "Quanto é 7 × 8?:": "B",
             "Qual é o nome do criador do personagem Mickey Mouse?:": "A"}
opções = [["A. Canadá", "B. China", "C. Estados Unidos", "D. Rússia"],
          ["A. 1500", "B. 1822", "C. 1889", "D. 1930"],
          ["A. Ouro", "B. Oxigênio", "C. Osmio", "D. Óxido"],
          ["A. 54", "B. 56", "C. 58", "D. 64"],
          ["A. Walt Disney", "B. Steven Spielberg", "C. George Lucas", "D. Stan Lee"]]

novo_jogo()

while jogar_novamente():
    novo_jogo()

print("FIM DO JOGO")
