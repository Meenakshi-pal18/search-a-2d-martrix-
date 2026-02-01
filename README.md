# search-a-2d-martrix-
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
       int m=matrix.size();
       int n=matrix[0].size();
       bool found=false;
       for(int i=0;i<m;i++){
        for(int j=0;j<n;j++){
            if(matrix[i][j]==target){
                found=true;
            }
        }
       } 
       return found;
    }
};
