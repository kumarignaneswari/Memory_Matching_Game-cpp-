#include<bits/stdc++.h>
using namespace std;

int main(){
	
	cout<<endl;
	cout<<endl;
	
	cout<<"    #----------------------------------------------------*   WELCOME TO MEMORY - MATCHING GAME   *----------------------------------------------------#"<<endl;
	cout<<endl;
	cout<<endl;
	cout<<"You should find a Matching Pair  "<<endl;
	cout<<endl;
	cout<<endl;
	int arr[]={1,1,2,2,3,3,4,4,5,5,6,6,7,7,8,8};
	vector<int>cards(arr,arr+16);
	srand(time(0));
	for(int i=cards.size()-1;i>=0;i--){
		int j=rand()%(i+1);
		swap(cards[i],cards[j]);
	}
	vector<vector<int> >Memory(4,vector<int>(4));
	int k=0;
	for(int i=0;i<4;i++){
		for(int j=0;j<4;j++){
			Memory[i][j]=cards[k++];
		}
	}
//	for(int i=0;i<4;i++){
//		for(int j=0;j<4;j++){
//			cout<<Memory[i][j]<<" ";
//		}
//		cout<<endl;
//	}
	cout<<endl;
	cout<<"GAME BOARD ---->"<<endl;
	cout<<endl;
	for(int i=0;i<4;i++){
		for(int j=0;j<4;j++){
			cout<<"*  ";
		}
		cout<<endl;
		cout<<endl;
}
cout<<endl;
cout<<endl;
cout<<"Enter your name here : "<<endl;
cout<<endl;
string s;
cin>>s;
string res;
for(int i=0;i<s.size();i++){
	res+=toupper(s[i]);
}
	int computerscore=0;
	int playerscore=0;
	set<int>seen;
	while(seen.size()<16){
		 while(true){
		 	cout<<endl;
		cout<<"pick any pair from 1 - 16 :"<<endl;
		cout<<endl;
		int x,y;
		cin>>x>>y;
		
        int r1=(x-1)/4;
        int c1=(x-1)%4;
        int r2=(y-1)/4;
        int c2=(y-1)%4;
        
        if(seen.count(x) || seen.count(y) || x==y){
        	cout<<endl;
        	cout<<"Invalid Choice .. Try Again\n";
        	cout<<endl;
        	continue;
		}
        if(Memory[r1][c1]==Memory[r2][c2] && !seen.count(x) && !seen.count(y)){
        	seen.insert(x);
        	seen.insert(y);
        	cout<<endl;
        	cout<<"Match found "<<endl;
        	cout<<endl;
        	playerscore++;
	}
	else{
		cout<<endl;
		cout<<"Wrong Match "<<endl;
		cout<<endl;
	}
	break;
}
//display
		for(int i=0;i<4;i++){
			for(int j=0;j<4;j++){
				int pos=i*4+j+1;
				if(seen.count(pos)){
				cout<<Memory[i][j]<<"  ";
			    }
				else{
				cout<<"*  ";
				}
			}
			cout<<endl;
			cout<<endl;
		}
		if(seen.size()>=16)break;
	
	cout<<"Computer's turn "<<endl;
	cout<<endl;
	vector<int>f;
	for(int i=0;i<4;i++){
		for(int j=0;j<4;j++){
			int pos=i*4+j+1;
			if(!seen.count(pos)){
				f.push_back(Memory[i][j]);
			}
		}
	}
	map<int,int>mpp;
	for(int i=0;i<f.size();i++){
		mpp[f[i]]++;
	}
	 map<int,int>::iterator it;
    int t = -1;
    for(it = mpp.begin(); it != mpp.end(); ++it) {
        if(it->second >= 2) {
            t = it->first;  // key
            break;
        }
    }
	if(t!=-1){
		for(int i=0;i<4;i++){
			for(int j=0;j<4;j++){
				int pos=i*4+j+1;
				if(Memory[i][j]==t && !seen.count(pos)){
					seen.insert(pos);
				}
			}
		}
		computerscore++;
		cout<<"Computer found a match\n";
	}
	else{
		cout<<"Computer not found a match\n";
	}
	cout<<endl;
	cout<<endl;
			//display
		for(int i=0;i<4;i++){
			for(int j=0;j<4;j++){
			int pos=i*4+j+1;
			if(seen.count(pos)) cout<<Memory[i][j]<<"  ";
			else cout<<"*  ";
			}
			cout<<endl;
			cout<<endl;
		}
		cout<<endl;
		cout<<res<<"'s score is : "<<playerscore<<endl;
		cout<<"COMPUTERS's score is : "<<computerscore<<endl;
	}
	cout<<endl;
	
	cout<<res<<"'s score --> "<<playerscore<<endl;
	cout<<endl;
	cout<<"COMPUTERS's score --> "<<computerscore<<endl;
	cout<<endl;
	cout<<"Game Over\n";
	if(playerscore>computerscore) cout<<"Congratulations...! you won the game\n"<<endl;
	else if(playerscore<computerscore)cout<<"Sorry...! Computer won the match.\n "<<endl;
	else cout<<"It is a tie\n";
	return 0;

	
	}
    
		
	
