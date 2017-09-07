1. add.java
import java.io.BufferedWriter;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardOpenOption;

public class add {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		Path FILE_PATH = Paths.get("D:/", "ERR.txt");
		String text = "\n Welcome to Java 8";

		// Writing to the file temp.txt
		try (BufferedWriter writer = Files.newBufferedWriter(FILE_PATH, StandardCharsets.UTF_8,
				StandardOpenOption.APPEND)) {
			writer.write(text);
		} catch (IOException e) {
			e.printStackTrace();
		}

	}

}

2. Combine.java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.InputStreamReader;
import java.io.OutputStreamWriter;

public class Combine {

	String file_name = "";
	String file_extend_name = "txt";
	BufferedReader br;
	BufferedWriter bw;
	FileOutputStream fos = null;
	FileInputStream fin = null;

	public Combine() {
		try {
			fos = new FileOutputStream("D:/comebine.txt");
			bw = new BufferedWriter(new OutputStreamWriter(fos));
		} catch (Exception e) {
		}
	}

	public void start() {
		try {
			String line = "";
			String msg = "";
			for (int i = 1; i < 3; i++) {

				if (i == 1) {
					file_name = "D:/ERR.txt";
				} else if (i == 2) {
					file_name = "D:/OPP.txt";
				}

				fin = new FileInputStream(file_name);

				br = new BufferedReader(new InputStreamReader(fin, "euc-kr"));

				while ((line = br.readLine()) != null) {
					System.out.println("message line " +line);
					msg += line + "\r\n";
				}
			}

			write_msg(msg);
		} catch (Exception e) {
		}

	}

	public void write_msg(String msg) {
		try {
			bw.write(msg);
			bw.newLine();
			bw.flush();

		} catch (Exception e) {
		}
	}

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		new Combine().start();
	}

}

3. FileAppend.java
import java.io.BufferedWriter;
import java.io.File;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.OutputStreamWriter;

public class FileAppend {

	public static void main(String[] args) throws IOException {
		// TODO Auto-generated method stub

		File logfile = new File("D:/final.txt");
		String msg = "fighting";
		
		FileOutputStream fos  = new FileOutputStream(logfile, true);
		BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(fos));
		bw.write(msg);
		bw.flush();
		bw.close();	
	}

}

4. Message.java

public class Message {

	public String command;
	public String to;
	
	public Message( String command, String to){
		this.command = command;
		this.to= to;
	}
}

5. QueueExample.java
import java.util.LinkedList;
import java.util.Queue;

public class QueueExample {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		Queue<Message> messageQueue = new LinkedList<Message>();
		
		messageQueue.offer( new Message("sendMail", "홍길동"));
		messageQueue.offer( new Message("sendSMS", "신용권"));
		messageQueue.offer( new Message("sendKakaotalk", "홍두깨"));
		
		
		while(!messageQueue.isEmpty()){
			Message message = messageQueue.poll();
			switch(message.command){
			case "sendMail":
				System.out.println(message.to + "님에게 메일을 보냅니다");
				break;
			case "sendSMS":
				 System.out.println(message.to + "님에게 SMS를 보냅니다");
				 break;
			case "sendKakaotalk":
				 System.out.println(message.to + "님에게 카카오톡을 보냅니다");
				 break;
				 
			
			}
		}
	}

}
6.SystemInExample.java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.File;
import java.io.FileWriter;
import java.io.IOException;
import java.io.InputStreamReader;

public class SystemInEx {

	public static void main(String[] args) throws IOException {
		// TODO Auto-generated method stub

		boolean run = true;
		int keyCode = 0;
		String strCategory[];
		String message = "";

		while (run) {
			InputStreamReader r = new InputStreamReader(System.in);
			BufferedReader b = new BufferedReader(r);
			File file = new File("D:/ERR.txt");
			FileWriter fw = new FileWriter(file, true);
			BufferedWriter bw = new BufferedWriter(fw);
			File file1 = new File("D:/OPP.txt");
			FileWriter fw1 = new FileWriter(file1, true);
			BufferedWriter bw1 = new BufferedWriter(fw1);
			String userInput = b.readLine();

			if (userInput.equals("Q")) {
				run = false;
				fw.close();
				System.exit(0);
			} else {
				System.out.println("문자를 입력하세요");
				strCategory = userInput.split("#");
				System.out.println("입력값은=="+strCategory[0]);
				System.out.println("입력값은=="+strCategory[1]);
				if (strCategory[0].equals("ERR")) {
					bw.write(strCategory[1]);
					bw.write("\r\n");
					bw.flush();
//					fw.write(strCategory[1]);
//					fw.write("/r/n");
//					fw.flush();
				} else if (strCategory[0].equals("OPP")) {
					bw1.write(strCategory[1]);
					bw1.write("\r\n");
					bw1.flush();
//					fw1.write(strCategory[1]);
//					fw1.write(/r/n);
//					Qfw1.flush();
				}
			}

		}

	}

}

7. ExecTest.java


public class TEST {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		Runtime rt = Runtime.getRuntime();
		String exeFile = " ";

		Process p;

		try {
			p = rt.exec(exeFile);
			p.waitFor();
		} catch (Exception e) {
			e.printStackTrace();
		}
	}

}

8. ThreadExtends.java
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.FileReader;
import java.io.IOException;
import java.io.OutputStreamWriter;

public class ThreadExtends extends Thread {

	public void run() {

		FileReader fr;
		try {

			String fileName = "";
			String line = "";
			String msg = "";

			for (int i = 0; i < 2; i++) {

				if (i == 0) {
					fileName = "D:\\ERR.txt";
				} else if (i == 1) {
					fileName = "D:\\OPP.txt";
				}
				fr = new FileReader(fileName);
				BufferedReader br = new BufferedReader(fr);

				while ((line = br.readLine()) != null) {
					msg += line + "\r\n";
				}
			}
			
			writeFile(msg);

		} catch (FileNotFoundException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}

	}
	
	public void writeFile(String msg) throws IOException{
		FileOutputStream fos  = new FileOutputStream("D:/final.txt");
		BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(fos));
		bw.write(msg);
		bw.flush();
		bw.close();
		
	}
}
9. ThreadTest.java

public class ThreadTest {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
			
		ThreadExtends threadExtends = new ThreadExtends();
		threadExtends.start();
	
	}

}

