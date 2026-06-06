// Sky gunn 3/17/2021
// Description:   create clone boxes, and   
// Sky Gunn
// Descrption: Caculate box width and lenght and height and use the sum to caulcte the volume while making a copy of the same box. 
// Date: March/22/2021

public class Box {

	//private class attributes
		private double width;
		private double length;
		private double height;
		private String label;
		
		
		private Box() {
			//By having a private constructor, outside users can not create an instance
			//with a default constructor :-D
		}
		
		public Box(double width, double length, double height,String label)
		{
				
				this.width=width;
				this.height=height;
				this.length=length;
				this.label=label;
				
				
					
			//Fill in code to copy w, l, h, name to width, length, height, label respectively
		}  
		
		public Box(Box cloneMe)
		{
			if(cloneMe == null) return;
			this.height= cloneMe.height;
			this.width = cloneMe.width;
			this.length = cloneMe.length;
			this.label= cloneMe.label;
			

			//Copy the attributes of cloneMe to this classes instance
		}
		public double getvolume() {
			return width*height*length;
		
		}
		public double getWidth() {
			return width;
		}

		public double getLength() {
			return length;
		}

		public double getHeight() {
			return height;
		}

		public String getLabel() {
			return label;
		}
		
}
