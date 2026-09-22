let lendo = false; // Estado inicial da leitura

function finalizarLeitura() {
    lendo = false; // Libera o botão quando a fala termina naturalmente
}

function lerEmVozAlta() {
    // 1. Se já está lendo, alterna entre Pausar e Continuar
    if (lendo === true) {
        if (speechSynthesis.paused === true) {
            speechSynthesis.resume(); // Continua de onde parou
        } else {
            speechSynthesis.pause();  // Pausa a fala
        }
        return; // Interrompe para não reiniciar a leitura
    }

    // 2. Se não está lendo, inicia uma nova leitura
    let conteudo = document.querySelector("main");
    let texto = conteudo.innerText;
    let fala = new SpeechSynthesisUtterance(texto);

    fala.lang = "pt-BR";
    fala.onend = finalizarLeitura; // Atualiza o estado ao terminar

    speechSynthesis.cancel(); // Cancela leituras anteriores/pendentes
    speechSynthesis.speak(fala);

    lendo = true; // Marca que a leitura está ativa
}
