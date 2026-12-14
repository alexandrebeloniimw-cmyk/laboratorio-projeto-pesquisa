# Vídeos de orientação das etapas

14 vídeos (um por etapa), de 26 a 45 segundos, feitos com o Cinematic Skill: narração com a voz "Cruz" (Gemini TTS, Google AI Studio), visual em azul-marinho e dourado, marca do Laboratório no canto. Cada vídeo tem capa (.jpg) e legendas (.vtt).

O laboratório mostra o vídeo na coluna lateral da etapa (objeto `VIDEOS` no index.html).

## Como refazer um vídeo
1. Ajuste o roteiro (6 frases por etapa) e grave a narração no AI Studio: voz Cruz; estilo "Português do Brasil. Professor experiente, voz grave, natural e acolhedora. Ritmo calmo e didático, com uma pausa clara entre as frases."
2. Cinematic Skill (github.com/Moh4696/cinematic-skill): split_takes.py → build_narration.py → render.py → build_sfx.py → mix_soundtrack.py → render.py --size 1280x720.
3. Sobreponha a marca (marca_h.png) no canto inferior esquerdo, 18 px da esquerda e 14 px da base, com fade de 0,5 s.
