Welcome to the Payphone wiki!

Программное обеспечение встроенной системы управления работой таксофона городской телефонной сети.
Таксофон предназначен для оказания платных услуг телефонной связи. Он подключен к
линии связи. В нем имеется кнопочная панель, дисплей, трубка со встроенным микрофоном и
громкоговорителем, приемник карт – устройство для считывания телефонных карт, используемых для оплаты разговора.
В начальном состоянии трубка таксофона повешена, дисплей потушен, таксофон не реагирует на нажатия кнопок и какие-либо сигналы из линии. При снятии трубки таксофон выдает на дисплей сообщение «Вставьте карту» и ожидает, когда пользователь вставит карту в приемник. Дальнейшее функционирование таксофона осуществляется только при вставленной карте.
Если карту вынимают, таксофон возвращается к началу и выдает сообщение о необходимости вставить карту. При попадании карты в приемник производится считывание информации с карты. Если кредит исчерпан или карта не пригодна (не удается узнать кредит), то таксофон выдает соответствующее сообщение на дисплей таксофона. Если карта может быть использована для оплаты, то на дисплей выдаётся количество «единиц» на карте, и на телефонную станцию
(АТС) подаётся сигнал «Трубка». При получении ответного сигнала «Тон» из линии таксофон
воспроизводит звуковой тон «Готов» (длинный непрекращающийся гудок) в трубку. При получении сигнала «Занято», в трубке воспроизводится тон «Занято» (короткие гудки).
После получения от АТС сигнала «Тон» от пользователя принимаются семизначный но-
мер вызываемого абонента, остальные нажатия на кнопки игнорируются. Когда пользователь
нажимает на кнопку с цифрой соответствующий ей сигнал «Цифра» передается АТС. Во время
набора номера введённые цифры отображаются на дисплее. В ответ на набранный номер от
АТС приходит либо сигнал «Занято», либо сигнал « Вызов». При получении сигнала « Вызов»
таксофон воспроизводит в трубку длинные гудки до того момента, когда АТС осуществит коммутацию и передаст сигнал « Данные». Таксофон воспроизводит данные, передаваемые с сигналом, в трубку. При получении данных из трубки, аппарат преобразует их в сигнал «Данные»
и передает их АТС. Во время разговора на дисплее ведётся отсчёт времени и уменьшается кредит на телефонной карте - каждые 15 секунд вычитается четверть «единицы». Обмен данными прерывается, в следующих случаях:
− исчерпан кредит;
− карта вынута из приемника;
− от АТС пришел сигнал «Занято»;
− повешена трубка таксофона.
Если трубка была повешена, аппарат посылает в линию сигнал «Конец» и выдает на дисплей сообщение «Выньте карту». После извлечения карты из приемника таксофон переходит в
начальное состояние.

Software embedded system controlling the operation of the payphone public telephone network.
The payphone is designed to provide pay telephone service. It is connected to
the lines of communication. It has a keypad, display, handset with built-in microphone and
speaker, receiver card reader phone card used for payment of the call.
In the initial state, the handset of the payphone is hung, the display is extinguished, the pay phone does not respond to button presses and the signals from the line. When removing the tube, a pay phone gives the display the message "Insert card" and waits until the user inserts the card into the receiver. The continued operation of the payphone is performed only when a card is inserted.
If the card is removed, the payphone goes back to the beginning and displays a message about the need to insert the card. If it enters the card into the receiver reads information from the card. If credit is exhausted or the card is not suitable (can't read the credits), the payphone displays a corresponding message on the display of the payphone. If the card can be used for payment, then the display shall be issued the number of units on the map, and the telephone exchange
(ATC) the signal is "Tube". When receiving a response signal "Tone" from the payphone
plays the sound of a tone "Ready" (the long incessant beep) in handset. When you receive a Busy tone, the phone plays a tone is "Busy" (short beeps).
After receiving the ATC signal "Tone" from the user but accepted the seven-figure-
measures the callee, the other key press is ignored. When the user
presses the button with the number corresponding to the signal "Digit" is passed to the PBX. During
dialing the entered digits are displayed. In response to a dialed number from
ATS comes with either a Busy signal or a ringing signal. When receiving the signal "Call"
payphone plays in the phone ringing until the moment when the ATS will carry out the switching and transmits the signal "Data". Payphone reproduces the data transmitted with the signal in the receiver. When retrieving data from a pipe, the apparatus converts the signal "Data"
and passes them to the PBX. During a call the display is counting time and reduced the credit on your calling card - once every 15 seconds is deducted a quarter of a "unit". The data exchange is interrupted in the following cases:
− exhausted credit;
card is removed from the receiver;
from ATS came a Busy signal;
− hanged the receiver of the pay phone.
If the tube was hung, the device sends the line signal "End" and gives the display the message "Remove card". After the card is removed from the receiver of the pay phone goes into
initial state.