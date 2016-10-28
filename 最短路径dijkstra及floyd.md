###  dijkstra






	public class Main {
	private static final int MAX = 10000;//表示当前两点不想连
	public static void dijkstra(int[][] graph){
		char[] node = {'A','B','C','D','E','F'}; //节点元素内容
		int[] D = new int[node.length]; //存储每个没有遍历的节点与已遍历节点之间的最小距离
		boolean[] isVisited = new boolean[node.length];//判断当前节点是否已经被遍历了
		isVisited[0] = true;//当前从第一个节点开始遍历
		int[] start = new int[node.length];//起始节点数组 初始起始节点都是0号节点
		for(int i = 0;i<node.length;i++){
			D[i] = graph[0][i]; //把与起始节点相连的点权值距离赋予给D数组
		}
		//执行N趟，找出当前所有节点
		for(int i=0;i<node.length-1;i++){
			int min = MAX;//最小值
			int index = 0;//最小值的索引
			//找出与已遍历节点相连的最小权值节点
			for(int j=0;j<D.length;j++){
				//如果当前节点没有被遍历过,并且与已遍历节点相连权值小于最小值
				if(!isVisited[j] && D[j] < min){
					min = D[j];
					index = j;
				}
			}
			if(min == 10000){
				continue;
			}
			System.out.println(node[start[index]]+"--->"+node[index]+" "+min); //输出效果
			isVisited[index] = true;//表示当前节点被访问了
			//重新调整D数组，因为此时被访问节点中多了一个
			for(int j = 0;j<D.length;j++){
				//假如当前节点没有访问过且当前与新加入被访问集合中的节点比原最小节点要小则修改赋值
				if( !isVisited[j] && min+graph[index][j] < D[j] ){
					D[j] = min+graph[index][j];
					start[j] = index; //修改当前位置的起始节点
				}
			}
		}
	}
	public static void main(String []args){
		int[][] graph = {{MAX,50,10,MAX,55,MAX},
						 {MAX,MAX,15,MAX,10,MAX},
						 {20,MAX,MAX,15,MAX,MAX},
						 {MAX,20,MAX,MAX,20,MAX},
						 {MAX,MAX,MAX,30,MAX,MAX},
						 {MAX,MAX,MAX,3,MAX,MAX}};
		dijkstra(graph);
	}}



### floyd





        public class Main {
	private static final int MAX = 1000;//这里之所以不用MAX_VALUE是因为这样的话在做++操作就会出现超界的情况出现负值

	/*
	 * floyd算法思路：找出当前任意两点之间的最短距离，初始的时候最短距离为当前两点之间相连的距离，
	 * 之后不断在两点之间不断加入其它顶点判断是否比原来的节点长度小，如果小的话就修改距离值
	 */
	public static void floyd(int[][] graph) {
		char[] node = { 'A', 'B', 'C' };
		int[][] D = new int[node.length][node.length];// 里面存储着任意两点之间的最短距离
		// 为D数组进行赋值，初始就是两点直接相连的距离
		for (int i = 0; i < node.length; i++) {
			for (int j = 0; j < node.length; j++) {
				D[i][j] = graph[i][j];
			}
		}
		// 核心算法，用于往两点中间插值，每一次循环插入一个节点，
		for (int k = 0; k < node.length; k++) {
			for (int i = 0; i < node.length; i++) {
				for (int j = 0; j < node.length; j++) {
					//如果经过当前插入节点之后的距离小于之前的距离，那么修改原值
					if(D[i][k] + D[k][j] < D[i][j]){
						D[i][j] = D[i][k] + D[k][j];
					}
				}
			}
		}
		//输出当前两点中最短值
		for(int i=0;i<node.length;i++){
			for(int j=0;j<node.length;j++){
				if(D[i][j] != MAX && i!=j){ //这里防止相同节点输出，因为当前给定图中可能出现环形
					System.out.println(node[i]+"----->"+node[j]+" "+D[i][j]);
				}
			}
		}
	}

	public static void main(String[] args) {
		int[][] graph = { { MAX, 4, 11 }, { 6, MAX, 2 }, { 3, MAX, MAX } };
		floyd(graph);
	}}
