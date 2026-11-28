---
Criado: "2026-10-01"
Hora: "16:18"
tags: Snippets_Uteis
Pai: "[[Desenvolvimento]]"
---

[↩️ Voltar](Desenvolvimento.md)
```table-of-contents
```
## Descrição

Estarei listando aqui todos os componentes de formulário usados por mim dentro do código:

### Container para formulários

Código
```html
<div class="form-group" style="margin-top: 10px;">
                    
</div>
```

CSS
```css
.form-group {
    margin-bottom: 20px;
    display: flex;
    flex-direction: column;
}
```
### Butão Horizontal completo

Código
```html
<button 
	@click=""
	type="button" class="form-button">Titulo</button>
```

CSS
```css
.form-button {
    -webkit-appearance: none;
    appearance: none;
    font-family: inherit;
    font-size: 15px;
    font-weight: 600;
    background-color: var(--destaque-color);
    color: #ffffff;
    border: none;
    border-radius: 6px;
    padding: 12px 24px;
    cursor: pointer;
    transition: background-color 0.2s ease;
    width: 100%;
}

.form-button:hover {
    background-color: var(--destaque-color);
}

.form-button:active {
    background-color: var(--destaque-color);
}
```
### Grupo de botão

Código
```html
<div class="btn_group">
    <button 
        @click=""
        type="button" style="background-color: var(--btn-background-color); color: var(--btn-background-color-invert)" class="form-button">Cancelar</button>
    <button 
        @click=""
        type="button" class="form-button">Salvar</button>                        
</div>
```

CSS
```css
.form-button {
    -webkit-appearance: none;
    appearance: none;
    font-family: inherit;
    font-size: 15px;
    font-weight: 600;
    background-color: var(--destaque-color);
    color: #ffffff;
    border: none;
    border-radius: 6px;
    padding: 12px 24px;
    cursor: pointer;
    transition: background-color 0.2s ease;
    width: 100%;
}

.form-button:hover {
    background-color: var(--destaque-color);
}

.form-button:active {
    background-color: var(--destaque-color);
}

.btn_group{
  display: flex;
  flex-direction: row;
  gap:1rem;
}
```
### Input de Texto

Código
```html
<div class="form-group">
	<label for="fname" class="form-label">Nome do Cliente/Acompanhante:</label>
    <input 
	    @change=""
	    placeholder="" type="text" id="" name=""
	    value="" 
	    class="form-input">
</div>
```

CSS
```css
.form-group {
    margin-bottom: 20px;
    display: flex;
    flex-direction: column;
}

/* Estilização das Labels */
.form-label {
    font-size: 17px;
    font-weight: 600;
    margin-bottom: 6px;
    color: var(--btn-text-background-color);
}

/* Reset e Estilo Flat para Inputs de Texto, Select e Textarea */
.form-input,
.form-select,
.form-textarea {
    -webkit-appearance: none;
    -moz-appearance: none;
    appearance: none;
    /* Zera o visual padrão do navegador */

    width: 100%;
    box-sizing: border-box;
    font-family: inherit;
    font-size: 15px;
    padding: 10px 12px;

    border: 2px solid #e2e8f0;
    border-radius: 6px;
    /* Bordas levemente arredondadas */
    background-color: #f8fafc;
    color: #1a202c;
    transition: border-color 0.2s ease, background-color 0.2s ease;
}

/* Estados de Foco */
.form-input:focus,
.form-select:focus,
.form-textarea:focus {
    outline: none;
    border-color: var(--destaque-color);
    /* Azul Flat */
    background-color: #ffffff;
}
```

### Campo de Texto

Código
```html
<textarea
	@change=""
	@input=""
	placeholder=""
	id="" name="" rows="" cols="" class="form-textarea"
    .value=""></textarea>
```

CSS
```css
/* Customizações específicas do Textarea */
.form-textarea {
    resize: vertical;
    min-height: 100px;
}
```

### Componente Select

Código
```html
<div class="form-group">
    <label for="parentesco" class="form-label">Qual o Parentesco?</label>
    <select 
        @change=""
        id="parentesco" name="parentesco" class="form-select">
        <option ?selected="" value="">legenda</option>
    </select>
</div>
```

CSS
```css
.form-group {
    margin-bottom: 10px;
    display: flex;
    flex-direction: column;
    gap:.5rem;
}
/* Customizações específicas do Select */
.form-select {
    cursor: pointer;
    background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%234a5568' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
    background-repeat: no-repeat;
    background-position: right 12px center;
    background-size: 16px;
    padding-right: 40px;
    /* Espaço para a seta customizada */
}

/* Reset e Estilo Flat para Inputs de Texto, Select e Textarea */

.form-select{
    -webkit-appearance: none;
    -moz-appearance: none;
    appearance: none;
    /* Zera o visual padrão do navegador */

    width: 100%;
    box-sizing: border-box;
    font-family: inherit;
    font-size: 15px;
    padding: 10px 12px;

    border: 2px solid #e2e8f0;
    border-radius: 6px;
    /* Bordas levemente arredondadas */
    background-color: #f8fafc;
    color: #1a202c;
    transition: border-color 0.2s ease, background-color 0.2s ease;
    
}

/* Estados de Foco */
.form-select:focus {
    outline: none;
    border-color: var(--destaque-color);
    /* Azul Flat */
    background-color: #ffffff;
    
}
```

### Duplo Radio Button Simples

Código
```html
<div @change="" class="radio-input">
    <label>
        <input ?checked="" 
        value="true" 
        name="value-radio" 
        id="value-1" 
        type="radio" />
        <span>S i m</span>
    </label>
    <label>
        <input ?checked="" 
        value="false" 
        name="value-radio" 
        id="value-2" 
        type="radio" />
        <span>N ã o</span>
    </label>
    <span class="selection"></span>
</div>
```

CSS
```css
.radio-input input {
    display: none;
}

.radio-input {
    --container_width: 100%;
    position: relative;
    display: flex;
    align-items: center;
    border-radius: 10px;
    background-color: #fff;
    color: #000000;
    width: var(--container_width);
    overflow: hidden;
    border: 1px solid rgba(53, 52, 52, 0.226);
}

.radio-input label {
    width: 100%;
    padding: 10px;
    cursor: pointer;
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 1;
    font-weight: 600;
    letter-spacing: -1px;
    font-size: 14px;
}

.selection {
    display: none;
    position: absolute;
    height: 100%;
    width: 50%;
    z-index: 0;
    left: 0;
    top: 0;
    transition: 0.15s ease;
}

.radio-input label:has(input:checked) {
    color: #fff;
}

.radio-input label:has(input:checked)~.selection {
    background-color: var(--destaque-color);
    display: inline-block;
}

.radio-input label:nth-child(1):has(input:checked)~.selection {
    transform: translateX(calc(50% / 20%));
}

.radio-input label:nth-child(2):has(input:checked)~.selection {
    transform: translateX(calc(50% * 2));
}
```
### Duplo RadioButton - Decorado

Código
```html
<div class="radio-container">
    <label class="radio-box aprovado">
        <input type="radio" name="status" value="aprovado">
        <span>Aprovado</span>
    </label>
    
    <label class="radio-box reprovado">
        <input type="radio" name="status" value="reprovado">
        <span>Reprovado</span>
    </label>
</div>
```

CSS
```css
/* Container principal responsivo */
.radio-container {
    display: flex;
    gap: 15px; /* Espaço entre os botões */
    width: 100%;
    max-width: 400px; /* Ajuste conforme a sua necessidade */
}

/* Estilo base para os botões */
.radio-box {
    flex: 1; /* Faz com que ambos ocupem o mesmo espaço proporcionalmente */
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 12px 20px;
    border-radius: 8px;
    cursor: pointer;
    font-weight: bold;
    transition: all 0.3s ease;
    border: 2px solid transparent;
}

/* Esconde o radio button nativo padrão */
.radio-box input[type="radio"] {
    display: none;
}

/* Estilo específico: APROVADO (cores neutras que mudam ao selecionar) */
.radio-box.aprovado {
    background-color: #f0fdf4;
    border-color: #bbf7d0;
    color: #166534;
}

.radio-box.aprovado input:checked + span,
.radio-box.aprovado:has(input:checked) {
    background-color: #22c55e;
    color: #ffffff;
    border-color: #16a34a;
}

/* Estilo específico: REPROVADO */
.radio-box.reprovado {
    background-color: #fef2f2;
    border-color: #fecaca;
    color: #991b1b;
}

.radio-box.reprovado input:checked + span,
.radio-box.reprovado:has(input:checked) {
    background-color: #ef4444;
    color: #ffffff;
    border-color: #dc2626;
}

/* Efeito ao passar o mouse */
.radio-box:hover {
    opacity: 0.9;
}
```

### Callouts

Código
```html
<div class="callout callout-warning">
    <div class="callout-icon">
        ⚠️
    </div>
    <div class="callout-content">
        <h4 class="callout-title">Atenção Necessária</h4>
        <p>Este é um aviso importante. Certifique-se de conferir todos os dados antes de prosseguir.</p>
    </div>
</div>
```

CSS
```css
/* Estilo Base da Div Callout */
.callout {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    padding: 16px 20px;
    margin: 16px 0;
    border-radius: 8px;
    border-left: 5px solid; /* Borda de destaque na esquerda */
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
    font-family: system-ui, -apple-system, sans-serif;
}

/* Tamanho e alinhamento do ícone */
.callout-icon {
    font-size: 1.25rem;
    line-height: 1.2;
    flex-shrink: 0; /* Impede o ícone de encolher */
}

/* Conteúdo de texto */
.callout-content {
    flex: 1;
}

.callout-title {
    margin: 0 0 4px 0;
    font-size: 1rem;
    font-weight: 600;
}

.callout-content p {
    margin: 0;
    font-size: 0.925rem;
    line-height: 1.5;
}

/* ==============================================
   ESTILO ESPECÍFICO: AVISO / ALERTA (WARNING)
   ============================================== */
.callout-warning {
    background-color: #fffbeb; /* Fundo amarelo suave */
    border-color: #f59e0b;     /* Borda amarela/laranja */
    color: #78350f;            /* Texto num tom escuro contrastante */
}

.callout-warning .callout-title {
    color: #92400e;            /* Título um pouco mais destacado */
}

/* Responsividade para telas muito pequenas */
@media (max-width: 480px) {
    .callout {
        padding: 12px 16px;
        gap: 12px;
    }
}
```

```css
/* Variação: Informação (Azul) */
.callout-info {
    background-color: #eff6ff;
    border-color: #3b82f6;
    color: #1e3a8a;
}

/* Variação: Sucesso (Verde) */
.callout-success {
    background-color: #f0fdf4;
    border-color: #22c55e;
    color: #14532d;
}

/* Variação: Erro/Perigo (Vermelho) */
.callout-danger {
    background-color: #fef2f2;
    border-color: #ef4444;
    color: #7f1d1d;
}
```
### Lista de Itens com btn de excluir

Código
```html
<ul id="lista-textos" class="lista-container">
    <!-- Exemplo estático de item (remova ou controle via JavaScript) -->
    <li class="item-lista">
        <span class="texto-item">Exemplo de texto dinâmico adicionado aqui.</span>
        <button class="btn-excluir" aria-label="Excluir item">x</button>
    </li>

    <li class="item-lista">
        <span class="texto-item">Exemplo de texto dinâmico adicionado aqui.</span>
        <button class="btn-excluir" aria-label="Excluir item">x</button>
    </li>

</ul>
```

CSS
```css
/* Lista */
.lista-container {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 1rem;
    max-height: 350px;
    overflow-y: auto;
}

/* Item da Lista */
.item-lista {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: var(--btn-background-color-invert);
    border: 1px solid var(--btn-border-color);
    padding: 12px 16px;
    border-radius: 8px;
    transition: all 0.2s ease;
}

.item-lista:hover {
    border-color: #cbd5d9;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.02);
}

/* Texto */
.texto-item {
    color: var(--btn-background-color);
    font-size: 0.95rem;
    word-break: break-word;
    margin-right: 15px;
}

/* Botão de Exclusão */
.btn-excluir {
    background: transparent;
    border: none;
    color: var(--destaque-color);
    font-size: 1.25rem;
    cursor: pointer;
    width: 28px;
    height: 28px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    transition: background-color 0.2s ease, color 0.2s ease;
}

.btn-excluir:hover {
    background-color: #ffeef0;
    color: #b31d28;
}
```

### CheckBox

Código
```html
 <div class="form-group-row">
	<input
		?checked=""
	    @change=""
	    type="checkbox" id="info" name="info" value="descricao" class="form-checkbox">
	<label for="info" class="form-label-inline">Valor</label>
</div>
```

CSS
```css
.form-group-row {
    margin-bottom: 15px;
    display: flex;
    align-items: center;
    gap: 8px;
}

/*CheackBox*/
/* Inputs de Seleção (Radio e Checkbox) */
.form-checkbox {
    -webkit-appearance: none;
    appearance: none;
    background-color: #f8fafc;
    margin: 0;
    font: inherit;
    color: var(--destaque-color);
    width: 18px;
    height: 18px;
    border: 2px solid #cbd5e1;
    display: grid;
    place-content: center;
    cursor: pointer;
    transition: border-color 0.2s ease;
}

.form-checkbox {
    border-radius: 4px;
    /* Levemente arredondado para checkbox */
}

/* Indicadores internos para Checkbox e Radio ativos */

.form-checkbox::before {
    content: "";
    width: 10px;
    height: 10px;
    transform: scale(0);
    transition: 120ms transform ease-in-out;
    background-color: currentcolor;
    clip-path: polygon(14% 44%, 0 65%, 50% 100%, 100% 16%, 80% 0%, 43% 62%);
    /* Formato de "Check" */
}
.form-checkbox:checked::before {
    transform: scale(1);
}

.form-checkbox:checked {
    border-color: var(--destaque-color);
}

.form-checkbox:focus {
    outline: 2px solid #ebf8ff;
}
.form-group-row label{
    color: var(--text-color);
}
```

````
### nome_formulario

Código
```html

```

CSS
```css

```
````
