---
Criado: "2026-10-20"
Hora: "15:38"
tags:  
Pai: "[[]]"
Descrição: 
---

[↩️ Voltar](HOME)
```table-of-contents
```
---

```json
{
	id: null, //codigo unico do técnico criado junto a sua ficha RPC.
	nome: null,
	perfil: null, //foto do técnico em base64
	cargo_atual: null,
	data_admissao: null,
	historico_upgrade: Object,
	resumo_perfil: null, //Resumo do técnico para monitoria.
	indicadores_performance: Object,
	gestao_ativos_seguranca: Object,
	softskills: Object, 
	habilidades_tecnicas: Object, 
	capacitacao: Object, 
	historico_geral: Object,
	logs: [], //Logs de alteração realizados na classe pelo operador atual.
}
```

`Objeto historico_upgrade`
```json
[ //Evoluão de cargo por dissídio ou mérito
	{
		data: null,
		cargo: null,
		categoria: null, //Dissídio/Mérito
	},
],

```

`indicadores_performance`
```json
quantidade_os = [
	{
		ano: "AAAA",
		mes: "MM",
		qtd: null,
		relatorio: null,
	}
]

media_diaria_os = [
	{
		ano: "AAAA",
		mes: "MM",
		media: null,
		relatorio: null,
	}
]

reincidencia = [
	{
		ano: "AAAA",
		mes: "MM",
		qtd_reincidencia: null,
		relatorio: null,
	}
]

ofensores = [
	{
		ano: "AAAA",
		mes: "MM",
		qtd_ofensores: null,
		relatorio: null,
	}
]

advertencias = [
	{
		ano: "AAAA",
		mes: "MM",
		CI: null,
		relatorio: null,
		data_criacao: "dd-mm-aaaa",
		data_alteracao: "dd-mm-aaaa",
		operador: "dd-mm-aaaa",
	}
]

tmr = [
	{
		ano: "AAAA",
		mes: "MM",
		tmr_pj: "HH:MM:SS",
		tmr_pf: "HH:MM:SS",
		relatorio: null,
	}
]

```

`gestao_ativos_seguranca`
```json
multas:[
	{
		ano: "AAAA",
		mes: "MM",
		CI: null,
		relatorio: null,
		data_criacao: "dd-mm-aaaa",
		data_alteracao: "dd-mm-aaaa",
		operador: "dd-mm-aaaa",
	}
]

sinitros:[
	{
		ano: "AAAA",
		mes: "MM",
		CI: null,
		relatorio: null,
		data_criacao: "dd-mm-aaaa",
		data_alteracao: "dd-mm-aaaa",
		operador: "dd-mm-aaaa",
	}
]

ativos:[
	{
		ano: "AAAA",
		mes: "MM",
		CI: null,
		relatorio: null,
		data_criacao: "dd-mm-aaaa",
		data_alteracao: "dd-mm-aaaa",
		operador: "dd-mm-aaaa",
	}
]

ferramental:[
	{
		ano: "AAAA",
		mes: "MM",
		CI: null,
		relatorio: null,
		data_criacao: "dd-mm-aaaa",
		data_alteracao: "dd-mm-aaaa",
		operador: "dd-mm-aaaa",
	}
]
```

`softskills`
```json
[
	{
		nome: null, //Nome da softskill
		nivel: 0, // nível de 1 a 5, 0 = não observado;
		relatorio_evolucional: [
			{
				nivel_avaliado: 0,
				relatorio: {
					data: null, 
					titulo: null, //(-/+ nível) Data atr
					elevado: false, // informa se foi adiciionado ou removido
					descricao: null // Relato
				 }//Motivo de ter subido ou regredido o nível.
			},
		],
	}
],
```

`habilidades_tecnicas`
```json
[
	{
		nome: null, //Nome da Hardskill (Competênia Técnica)
		categoria: null, // Categoria cadastrada ao qual a competência pertence;
		nivel: null, //nível de 0 a 5;
		historico_evolucional: [
			{
				nivel_avaliado: 0,
				relatorio: {
					data: null, 
					titulo: null, //(-/+ nível) Data atr
					elevado: false, // informa se foi adiciionado ou removido
					descricao: null // Relato
				 }//Motivo de ter subido ou regredido o nível.
			},
		],
	}
],
```

`capacitacao`
```json
[
	{
		nome: null, //Nome da capacitação
		data: null, //Data da conclusão
		relatorio: null, //Caso o técncio n conclua a capacitação, devemos justificaresse relatório.
		codigo_ci: null, //codigo de comunicado interno em caso de reciclagemreinamento
		categoria: null, //treinamento, reciclagem, cursos, fiberschool
		plataforma: null, //fiberschool, nome de outras plataforma, ou etecc em caso de reclagem ou treino interno.
		local_treino: null, //Onde foi aplicado o treinamento/reciclagem
		nota: 0, //VAlor quando aplicável (Treinamento/REciplagem)
	}
],
```

`historico_geral`
```json
[
	{
		tipo: null, //feedback ou proatividade
		data: null,
		categoria:null, //Positivo/Negativo/Neutro para categoria de feedback
		relatorio: null,
		operador: "",
        data_alteracao: "",
	}
]
```
