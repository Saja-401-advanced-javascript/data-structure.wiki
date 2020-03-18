

class Node {
    constructor(value, left = null, right = null) {
        this.value = value,
            this.left = left,
            this.right = right
    }
}


class BinaryTree {
    constructor(root = null) {
        this.root = root
    }

    preOrder(){
        let storage = [];
        let iterate = (node) => {
            storage.push(node.value);
            if(node.left){
                iterate(node.left);
            }  if(node.right){
                iterate(node.right)
            }

        }
        
        iterate(this.root)
        return storage;
        
    }
    inOrder(){
        let storage = [];
        let iterate = (node) => {
            if(node.left){
                iterate(node.left);
            } 
            storage.push(node.value);
             if(node.right){
                iterate(node.right)
            }

        }
        
        iterate(this.root)
        return storage;
        
    }
    postOrder(){
        let storage = [];
        let iterate = (node) => {
            if(node.left){
                iterate(node.left);
            } 
             if(node.right){
                iterate(node.right)
            }

            storage.push(node.value);
        }
        
        iterate(this.root)
        return storage;
        
    }

add(val){
        if(this.root === null){
            this.root = new Node(val);
        } else {
            this.insert(val, this.root)
        }
    }

    insert(val, node){
        if(val> node.value){
            if(node.right === null){
                node.right = new Node(val)
            } else {
                this.insert(val, node.right)
            }
        } else if(val <= node.value){
            if(node.left === null){
                node.left = new Node(val)
            } else {
                this.insert(val, node.left)
            }
        }
    }
       contain(val){
       return this.search(val, this.root)
    }

    search(val, node){
        if(node === null){
            return false
        }

        if(val === node.value){
            return true
        } else if(val > node.value){
            return this.search(val, node.right)
        } else if(val < node.value){
            return this.search(val, node.left)
        }
    }

        fizzBuzzTree(root) {
           if (root === null) {
            return 'the tree is empty';
        }
        if (root.value % 3 === 0 && root.value % 5 === 0) {
            root.value = 'fizzbuzz'
        } else if (root.value % 3 === 0) {
            root.value = 'fizz'
        } else if (root.value % 5 === 0) {
            root.value = 'buzz'
        }

        this.fizzBuzzTree(root.left)
        this.fizzBuzzTree(root.right)
  }

  
  breadthFirstTraversal(current) {
    let output = [];
    let arr = [];
    arr.push(current)

    while(arr.length > 0){
    let current = arr.shift()    
    output.push(current.value);
    if(current.left !== null){
      arr.push(current.left)
    }
    if(current.right !== null){
      arr.push(current.right)
    }
  
    }
    return output
  }

  findMax(tree){
   let arr = tree.preOrder();
   let max = 0;
   for(let i =0; i< arr.length; i++){
     if(arr[i] > max){
       max = arr[i]
     }
   }
   return max
  }

   SumOfOdd(tree){
   let arr = tree.preOrder();
   console.log(arr)
   let sum = 0;
   for(let i =0; i< arr.length; i++){
     if(arr[i] %2 !==0){
       sum = arr[i] +sum
     }
   }
   return sum
  }

  filesNum(){
    let sum = 0;
    let iterate = (node)=> {
      if(node.right ===null && node.left ===null){
        sum++
      } 
     if(node.left) iterate(node.left);
     if(node.right) iterate(node.right)
    }
    iterate(this.root)
    return sum
 
}}






  // let nodeA = new Node('5');
  //   let nodeB = new Node('2');
  //   let nodeC = new Node('10');
  //   let nodeD = new Node('6');
  //   let nodeE = new Node('4');

  //   nodeA.left = nodeB;
  //   nodeA.right = nodeC;
  //   nodeC.left = nodeD;
  //   nodeC.right = nodeE;

        let tree = new BinaryTree(null);
        tree.add(5)
        tree.add(2)
        tree.add(10)
        tree.add(4)
        tree.add(6)
        tree.add(15)
        // tree.fizzBuzzTree(tree.root)
        
        console.log(tree.filesNum())


