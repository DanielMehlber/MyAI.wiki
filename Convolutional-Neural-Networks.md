This is how you use CNNs in MyAI
```C++
#include "myai.h"
//#include "CNN.h" for single use

int main{
    myai::cnn::Network net{
        new myai::cnn::Layer(100),
        new myai::cnn::Layer(50),
        new myai::cnn::Layer(2)
    };
    
    //Input
    myai::cnn::Layer& input = net.input_layer(); //Or net[0];
    for(myai::cnn::Neuron& n : input)
        n = 1.0f; //n.value = 1.0f;

    //Compute
    net(); //net.compute();
    
    //Output
    myai::cnn::Layer& output = net.output_layer();
    auto& value = net.values(); //std::vector<float>
   
    return 0; 
}
```

```Python
import myai

def main():
    layers = [
        Layer(100), Layer(50), Layer(2)
    ]
    cnn = CNN(layers)
    cnn.input = [...]
    cnn.compute()
    output = cnn.output()
```


