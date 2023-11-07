# **Relatório do Projeto - Calculadora JavaFX**
![Icon](https://github.com/joseldsn/CalculadoraPOO2-Java_Trabalho-Final/blob/main/img/FlatIcon_Calculator.png)
![Interface Gráfica_JavaFX](https://github.com/joseldsn/CalculadoraPOO2-Java_Trabalho-Final/blob/main/img/Interface%20Gr%C3%A1fica_Calculadora.png)
## **1. Introdução**
### **1.1 O Sistema e sua Funcionalidade**
O sistema desenvolvido é uma calculadora JavaFX que permite aos usuários realizar operações matemáticas básicas, como adição, subtração, multiplicação, divisão e operações unárias, como calcular o quadrado de um número e a raiz quadrada. A calculadora oferece uma interface gráfica amigável que permite aos usuários inserir números, escolher operadores e ver o resultado das operações em tempo real.

### **1.2 Motivação**
A motivação para o desenvolvimento deste software foi criar uma aplicação que demonstrasse a aplicação de conceitos de Programação Orientada a Objetos, princípios de design e padrões de projeto. A escolha de uma calculadora como projeto permitiu a aplicação prática desses conceitos de maneira clara e significativa. Além disso, o projeto proporcionou a oportunidade de aprender a criar uma interface gráfica usando JavaFX e explorar o uso de padrões de projeto comuns.

## **2. Padrões de Projeto**
### **2.1 Adapter Pattern**
O padrão Adapter foi aplicado na classe UnaryOperationAdapter. Esta classe atua como um adaptador para operações unárias, permitindo que operações unárias sejam usadas no contexto de operações binárias. Aqui está um trecho de código que ilustra o uso desse padrão:
`public class UnaryOperationAdapter implements Operation {
    private final UnaryOperation unaryOperation;

    public UnaryOperationAdapter(UnaryOperation unaryOperation) {
        this.unaryOperation = unaryOperation;
    }

    @Override
    public double calculate(double num1, double num2) {
        // Ignora num2 e usa apenas num1 para operações unárias
        return unaryOperation.calculate(num1);
    }
}
`

### **2.2 Factory Pattern**
O Factory Pattern foi aplicado na classe OperationFactory. Nesta classe, o Factory Pattern é utilizado para criar instâncias de diferentes tipos de operações matemáticas com base no operador fornecido. Isso promove a criação de objetos sem a necessidade de especificar a classe exata do objeto que será criado, tornando o código mais flexível e reutilizável.

Aqui está um trecho de código que ilustra o uso desse padrão:
`public class OperationFactory {
    private final Map<String, Operation> operations;

    public OperationFactory() {
        operations = new HashMap<>();
        operations.put("+", new AdditionOperation());
        operations.put("-", new SubtractionOperation());
        operations.put("*", new MultiplicationOperation());
        operations.put("/", new DivisionOperation());
        operations.put("square", new UnaryOperationAdapter(new SquareOperation()));
        operations.put("sqrt", new UnaryOperationAdapter(new SquareRootOperation()));
    }

    public Operation getOperation(String operator) {
        return operations.get(operator);
    }
}
`
### **2.3 Template Method Pattern**
O Template Method Pattern foi aplicado na classe Calculator. Nesta classe, o Template Method é usado para definir um esqueleto de algoritmo para o cálculo de operações matemáticas, com etapas específicas delegadas para as subclasses. Isso permite que as operações matemáticas sejam implementadas de forma flexível e mantendo a estrutura geral do cálculo consistente.

### **2.4 Strategy Pattern**

O Strategy Pattern é aplicado implicitamente nas operações matemáticas. Cada classe de operação, como AdditionOperation, SubtractionOperation, MultiplicationOperation, DivisionOperation, SquareOperation e SquareRootOperation, implementa a interface Operation. Isso permite que diferentes estratégias de cálculo sejam usadas de maneira intercambiável no contexto da calculadora.

### **2.5 Singleton Pattern**
o Singleton Pattern garante que haverá uma única instância e na da classe Calculator, é útil quando se deseja manter um estado consistente da calculadora durante a execução do programa.

## **3. Princípios de Projeto**
### **3.1 Princípio de Responsabilidade Única (SRP)**
O Princípio de Responsabilidade Única foi aplicado nas seguintes classes:

CalculatorController: Responsável pelo controle da interação com a interface gráfica.
Calculator: Responsável pelo cálculo das operações matemáticas.
OperationFactory: Responsável pela criação de instâncias de operações matemáticas.

### **3.2 Princípio de Aberto/Fechado (OCP)**

O Princípio de Aberto/Fechado foi aplicado na classe OperationFactory. Esta classe está fechada para modificação, uma vez que sua lógica de criação de operações não precisa ser alterada sempre que novas operações são adicionadas. Ela está aberta para extensão, permitindo a adição de novos tipos de operações sem alterar a classe existente.

### **3.3 Princípio de Inversão de Dependência (DIP)**
O Princípio de Inversão de Dependência (DIP) é aplicado na classe Calculator. Ela depende de uma abstração, a interface OperationFactory, em vez de depender de implementações específicas de operações. Isso reduz o acoplamento entre as classes, tornando o código mais flexível e permitindo a troca de implementações de operações sem afetar a classe Calculator.

### **4. Framework (Opcional)**

Embora tenhamos optado por não incorporar um framework específico em nosso projeto, é importante destacar que utilizamos a biblioteca JavaFX para a criação da interface gráfica. Embora JavaFX seja uma biblioteca gráfica e não um framework completo, possui semelhanças com um framework em vários aspectos.

Aqui estão algumas semelhanças entre o uso de JavaFX e o uso de um framework:

Conjunto de Componentes: JavaFX fornece uma variedade de componentes de interface de usuário prontos para uso, semelhantes aos recursos oferecidos por frameworks.

Arquitetura de Eventos: JavaFX segue um modelo de programação baseado em eventos, semelhante à arquitetura de eventos comum em muitos frameworks.

Personalização: JavaFX permite personalizar a aparência e o comportamento dos componentes, como em muitos frameworks.

Embora não seja um framework no sentido tradicional, JavaFX desempenha um papel semelhante ao fornecer recursos que facilitam o desenvolvimento da interface do usuário.

### **5. Conclusão**

Durante o desenvolvimento deste projeto, aprendemos várias lições valiosas relacionadas a boas práticas de projeto de software. Alguns dos principais aprendizados incluem:
A importância de aplicar princípios de design, como o Princípio de Responsabilidade Única (SRP), Princípio de Aberto/Fechado (OCP) e Princípio de Inversão de Dependência (DIP), para criar um código mais organizado, flexível e de fácil manutenção.

A compreensão de como os padrões de projeto, como o Adapter e Factory, podem ser aplicados para resolver problemas comuns de design de software.

A experiência prática de criar uma interface gráfica usando JavaFX e integrá-la com a lógica de negócios.

A valorização da documentação e da clareza do código, tornando-o mais legível e compreensível.

-------------------------------
_**José Luzia da Silva Neto - UFU**_