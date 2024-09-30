# Introdução ao Deepstream:
[Documentation](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Overview.html) | [DeepStream On WSL](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_on_WSL2.html)
::: video
<iframe width="560" height="315" src="https://www.youtube.com/embed/m--Ls6lDo5o?si=rpfKLea4Hs1rQnQk" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
:::




# Introdução ao TAO ToolKit:
[TAO Toolkit Quick Start Guide](https://docs.nvidia.com/tao/tao-toolkit/text/tao_toolkit_quick_start_guide.html#running-tao-toolkit-apis)
::: video
<iframe width="560" height="315" src="https://www.youtube.com/embed/p-_zW__bOFc?si=_pWYDDqJoIJe1Y0A" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
:::



# NVIDIA DeepStream Application Workflow

A **NVIDIA DeepStream** é uma plataforma poderosa para o desenvolvimento de soluções de visão computacional em tempo real, especialmente voltada para análises de vídeo em grande escala. A seguir, explicarei cada componente deste fluxo e como eles interagem dentro de uma aplicação DeepStream para IA.

![image.png](/.attachments/image-2daa6f7a-521c-49f6-8203-4fc6ef6a6050.png)

## Fluxo Geral da Aplicação DeepStream

<ol>
    <li><details><summary><strong>Entrada de Sensores</strong></summary>
        A entrada de dados vem de várias fontes, como <strong>câmeras de vídeo, microfones ou sensores IoT</strong>. Essas fontes capturam dados brutos, como vídeo ou áudio, que precisam ser processados.
    </details></li>
    <li><details><summary><strong>Captura e Decodificação</strong></summary>
        Nesta fase, os dados capturados são <strong>decodificados</strong> em formatos utilizáveis pela IA. Aqui, a entrada é transformada em frames de vídeo que podem ser processados pelos pipelines da aplicação.
    </details></li>
    <li><details><summary><strong>Pré-processamento e Batching</strong></summary>
        Os dados decodificados são então <strong>pré-processados</strong>, que pode incluir redimensionamento de imagens, normalização ou outras técnicas de preparação de dados. <strong>Batching</strong> agrupa múltiplas amostras de dados para processá-las em paralelo, o que otimiza o desempenho da inferência da IA.
    </details></li>
    <li><details><summary><strong>Inferência de IA</strong></summary>
        Aqui é onde a IA entra em ação. O modelo de aprendizado de máquina (treinado previamente) realiza a <strong>inferência</strong> com base nos dados de entrada processados. Nesta fase, podem ser usados modelos de frameworks populares como <strong>TensorFlow</strong>, <strong>PyTorch</strong>, ou <strong>ONNX</strong>, além de modelos otimizados da NVIDIA que podem ser adaptados usando o <strong>TAO Toolkit</strong>.
        <br>A inferência é gerida pela plataforma <strong>Triton Inference Server</strong>, que oferece suporte a diversos modelos de IA e facilita a inferência de alto desempenho em escala.
    </details></li>
    <li><details><summary><strong>Tracking dos Objetos</strong></summary>
        Após a inferência, a aplicação DeepStream pode realizar o <strong>tracking</strong> (rastreamento) de objetos detectados em tempo real, mantendo um acompanhamento contínuo do movimento ou comportamento desses objetos através de múltiplos frames.
    </details></li>
    <li><details><summary><strong>Regras de Negócios e Análise</strong></summary>
        Nesta fase, regras específicas de negócio são aplicadas aos dados gerados pela inferência de IA. Isso pode incluir a detecção de eventos ou comportamentos específicos, análise de padrões e geração de insights em tempo real.
    </details></li>
    <li><details><summary><strong>Composição</strong></summary>
        A composição final dos dados ocorre após a análise, onde as informações processadas são formatadas para entrega ou exibição em sistemas de visualização, relatórios ou dashboards.
    </details></li>
</ol>



## Integrações e Ferramentas

<ol>
    <li><details><summary><strong>NGC (NVIDIA GPU Cloud)</strong></summary>
        A <strong>NGC</strong> oferece modelos pré-treinados otimizados para GPUs NVIDIA, prontos para serem adaptados e implantados em aplicações DeepStream. Esses modelos podem ser baixados e utilizados com modificações mínimas, facilitando o desenvolvimento de soluções avançadas de IA.
    </details></li>
    <li><details><summary><strong>TAO Toolkit</strong></summary>
        O <strong>TAO Toolkit</strong> permite que desenvolvedores ajustem e treinem modelos de IA otimizados da NVIDIA ou outros modelos pré-existentes. Ele simplifica a adaptação de modelos para tarefas específicas, fornecendo modelos prontos para produção.
    </details></li>
    <li><details><summary><strong>Modelos Open Source</strong></summary>
        O DeepStream oferece suporte a modelos <strong>open-source</strong> de frameworks populares, como <strong>TensorFlow</strong>, <strong>PyTorch</strong> e <strong>ONNX</strong>, proporcionando flexibilidade ao integrar diferentes tipos de redes neurais treinadas.
    </details></li>
    <li><details><summary><strong>Triton Inference Server</strong></summary>
        O <strong>Triton Inference Server</strong> é utilizado como o servidor de inferência, oferecendo suporte a diferentes frameworks de IA e permitindo a implantação de inferências de alta performance em larga escala.
    </details></li>
    <li><details><summary><strong>Protocolos de Mensageria</strong></summary>
        Após a inferência, os resultados podem ser enviados através de <strong>protocolos de mensageria</strong> (como MQTT, Kafka, RabbitMQ), permitindo a integração com outros sistemas ou análises adicionais. Esses protocolos facilitam a comunicação entre diferentes componentes do sistema, como armazenamento de dados ou servidores de análise.
    </details></li>
    <li><details><summary><strong>Deploy com Container Builder</strong></summary>
        Com o <strong>Container Builder</strong>, é possível implantar a aplicação de IA em qualquer infraestrutura, seja na nuvem ou localmente. Isso assegura a consistência em diferentes ambientes e facilita o escalonamento da aplicação.
    </details></li>
    <li><details><summary><strong>Rivermax</strong></summary>
        <strong>Rivermax</strong> é uma API da NVIDIA que otimiza a transmissão de vídeo em redes 100G Ethernet. Ela pode ser integrada ao DeepStream para reduzir a latência na transmissão de dados em tempo real, tornando as aplicações mais eficientes e responsivas.
    </details></li>
</ol>


---

Este fluxo descreve a maneira como a plataforma **DeepStream** pode ser usada para desenvolver, treinar e implantar aplicações de visão computacional em tempo real, integrando modelos de IA, realizando inferências e rastreamento de objetos com alto desempenho e flexibilidade. 

--- 


## Cursos:
- [X] [Página de Cursos Deep Learning NVIDIA](https://www.nvidia.com/pt-br/training/online/)
- [X] [Develop Custom Object Detection Models with NVIDIA and Azure Machine Learning](https://learn.microsoft.com/en-us/training/paths/develop-custom-object-detection-models-with-nvidia-and-azure-machine-learning/)