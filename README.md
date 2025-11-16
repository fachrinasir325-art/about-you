#include <iostream>
#include <thread>
#include <chrono>
#include <vector>
#include <string>

using namespace std;

void print_lirik(){
    vector<pair<string,double>>
	baris= {
        {"Do you think i have forgetten?", 0.11},
        {"Do you think i have forgetten?", 0.11},
        {"Do you think i have forgetten?", 0.18},
        {"About you?", 0.3},
        {"There was something about you that now I can't remember", 0.06},
        {"It's the same damn thing that made my heart surrender", 0.07},
        {"And I miss you on a train, I miss you in the morning", 0.1},
        {"I never know what to think about", 0.12},
        {"I think about youuu", 0.14},
    };

    vector<double> jeda = {1.2, 1.2, 0.5, 3.4, 0.5, 0.5, 0.5,0.5};

    for (size_t i=0; i<baris.size(); ++i){
        for (char c : baris[i].first){
            cout<<c;
            cout.flush();
            this_thread::sleep_for(chrono::duration<double>(baris[i].second));
        }
        cout<<endl;
        if (i<jeda.size()){
            this_thread::sleep_for(chrono::duration<double>(jeda[i]));
        }
    }
}

int main(){
    print_lirik();
    return 0;
}
