class Node {
  constructor(value = null, left = null, right = null){
    this.value = value;
    this.left = left;
    this.right = right
  }
}

class BST {
  constructor(root = null){
    this.root = root;
  }

  add(val){
      if(this.root === null){
        this.root = new Node(val)
      } else{
        return this.insert(val, this.root)
      }
  }

  insert(val, node){
    if(val >= node.value){
      if(node.right === null){
        node.right = new Node(val)
      } else {
        this.insert(val, node.right)
      }
    }
    
     if(val < node.value){
      if(node.left === null){
        node.left = new Node(val)
      } else {
        this.insert(val, node.left)
      }
    }

  }

  breadthFirstSearch(current){
    let output = [];
    let arr = [];
    arr.push(current)
    while(arr.length > 0){
      let current = arr.shift()
      // console.log(current.value)
      output.push(current.value)
      if(current.left) arr.push(current.left);
     if(current.right) arr.push(current.right)
    }

    return output

  }
  breadthFirstSearchq(current){
  let q = new Queue(null)
  let output = [];
  q.enqueue(current);
  while(q.size() > 0){
    current = q.dequeue()
    output.push(current.value)
    if(current.left !== null) q.enqueue(current.left);
    if(current.right !== null) q.enqueue(current.right)
  }
  return output

  }

  inOrder(){
    let output = []
    let iterate = node =>{
      if(node.left){
        iterate(node.left)
      }
      output.push(node.value)

      if(node.right){
        iterate(node.right)
      }
    }
    iterate(this.root)
    return output

  }

  preOrder(){
    let output = [];
    let iterate = node => {
      output.push(node.value);
      if(node.left) iterate(node.left);
      if(node.right) iterate(node.right)
    }
    iterate(this.root);
    return output
  }

  postOrder(){
       let output = [];
    let iterate = node => {
      if(node.left) iterate(node.left);
      if(node.right) iterate(node.right)
      output.push(node.value);
    }
    iterate(this.root);
    return output

  }

  maxVal(tree){
    let max = 0
    let arr = tree.preOrder();
    for (let i = 0; i<arr.length; i++){
      if(arr[i] > max) {
        max = arr[i]
      }
    }
    return max
  }

  minVal(node){
    let current = node
    while(current.left){
      current = current.left
    }
    return current.value
  }

  minVal2(tree){
    let arr = tree.preOrder();
    console.log(arr)
    let arr2 = arr.sort((a,b) => {
   return a>b
   })
  return arr2[0]
  }

  isBST(node){
   if(!node){
     return true; 
  }

  if(node.left != null && node.left.value > node.value){ 
    return false;
  }

  if(node.right !=null && node.right.value < node.value) {
    return false;
  }

  if(!isBST(node.left) || !isBST(node.right)) {
    return false;
  }

  return true;  
}

}

 

class Queue{
  constructor( ){
    this.arr = []
  }
  enqueue(val){
   this.arr.push(val)
  }
  dequeue(){
  return this.arr.shift()
  }

  size(){
  return this.arr.length
  }
}

let tree = new BST(null)
tree.add(5)
tree.add(6)
tree.add(4)
tree.add(5)
tree.add(10)
tree.add(11)
tree.add(3)
tree.add(1)
tree.add(2)
tree.add(1.5)
console.log(tree.isBST(tree.root))

// let q = new Queue()
// console.log(q)