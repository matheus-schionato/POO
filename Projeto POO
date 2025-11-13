class Item:
    def __init__(self, data, descricao, setor, id, localidade, exposicao, nome, custo):
        self.data = data
        self.descricao = descricao
        self.setor = setor
        self.id = id
        self.localidade = localidade
        self.exposicao = exposicao
        self.nome = nome
        self.custoMes = custo

    def setCustoExposicao(self, custo):
        self.custoMes = custo

    def getInfo(self):
        print(f"\n Data origem: {self.data} || Descrição: {self.descricao} || Setor: {self.setor} || ID: {self.id} || \
Localidade de origem: {self.localidade} || Exposição: {self.exposicao} || Nome: {self.nome} || \
Custo mensal: {self.custoMes}")

class Obras(Item):
    def __init__(self,  data, descricao, setor, id, localidade, exposicao, nome, custo, movimentoArtistico, restaurado = False, dataRestauracao = None, autor = "Desconhecido"):
        super().__init__(data, descricao, setor, id, localidade, exposicao, nome, custo)
        self.autor = autor
        self.movimentoArtistico = movimentoArtistico
        self.restaurado = restaurado
        self.dataRestauracao = dataRestauracao

    def restaurarObra(self, custo, tipo, data):
        self.custo = custo
        self.tipo = tipo
        self.dataRestauracao = data
        self.restaurado = True

    def getInfo(self):
        print(f"\n Data origem: {self.data} || Descrição: {self.descricao} || Setor: {self.setor} || ID: {self.id} || \
Localidade de origem: {self.localidade} || Exposição: {self.exposicao} || Nome: {self.nome} || \
Custo mensal: {self.custoMes} || Movimento artistico: {self.movimentoArtistico} || Autor da obra: {self.autor} || Restaurado: {self.restaurado} \
|| Data restauração: {self.dataRestauracao}")

class Artefatos(Item):
    def __init__(self,  data, descricao, setor, id, localidade, exposicao, nome, custo, epoca, fossil, mineral, origemHumana):
        super().__init__(data, descricao, setor, id, localidade, exposicao, nome, custo)
        self.epoca = epoca
        self.fossil = fossil
        self.mineral = mineral
        self.origemHumana = origemHumana
        self.emprestado = False

    def reservaEstudo(self, pesquisador, instituicao):
        self.exposicao = False
        self.pesquisador = pesquisador
        self.instituicao = instituicao
        self.emprestado = True

    def getInfo(self):
        print(f"\n Data origem: {self.data} || Descrição: {self.descricao} || Setor: {self.setor} || ID: {self.id} || \
Localidade de origem: {self.localidade} || Exposição: {self.exposicao} || Nome: {self.nome} || \
Custo mensal: {self.custoMes} || Epoca origem: {self.epoca} || Fossil: {self.fossil} || Mineral: {self.mineral} || \
Feito pelo humano: {self.origemHumana}")
        if self.emprestado == True:
            print(f"O item está emprestado para {self.pesquisador}, vinculado à instituição {self.instituicao}")

a1 = Artefatos("2000", "Pedra", "Geologia", 9999, "Georgia", True, "Pedra", 9, "Contemporanea", False, True, False)
o1 = Obras("1900", "Oleo sobre tela", "Pinturas", 134, "França", True, "Obra prima", 500, "Barroco", False, '', "Carlos")

a1.setCustoExposicao(500)
a1.getInfo()
o1.getInfo()

o1.restaurarObra(500, "Reintegração cromática", "23 de agosto de 2025")
o1.getInfo()

a1.reservaEstudo("Joao", "IFPR")
a1.getInfo()

