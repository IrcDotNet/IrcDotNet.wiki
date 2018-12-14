Welcome to the IrcDotNet wiki!

The source code samples folder contains examples of how to use IrcDotNet.

Here is another example usage based on the Standard Irc Client and WPF. 

It was intended as a quick test of IrcDotNet and not an example of good coding practice.

`

<Window x:Class="IrcDotNetTest.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:IrcDotNetTest"
        mc:Ignorable="d"
        Title="MainWindow" Height="450" Width="800" Closing="Window_Closing">
    <DockPanel>
        <StackPanel DockPanel.Dock="Top" HorizontalAlignment="Left" Orientation="Horizontal" >
            <Button Click="ConnectButton_Click" Width="30" Height="30" VerticalAlignment="Center" >
                <TextBlock Text="Connect" />
            </Button>
            <Button Click="DisconnectButton_Click" Width="30" Height="30" VerticalAlignment="Center" >
                <TextBlock Text="Disconnect" />
            </Button>
            <Button Click="JoinButton_Click" Width="30" Height="30" VerticalAlignment="Center" >
                <TextBlock Text="Join" />
            </Button>
            <Button Click="LeaveButton_Click" Width="30" Height="30" VerticalAlignment="Center" >
                <TextBlock Text="Part" />
            </Button>
        </StackPanel>
        <TextBox Name="tbMultiLine" TextWrapping="Wrap"  AcceptsReturn="True"  VerticalScrollBarVisibility="Visible"/>

    </DockPanel>
</Window>

`

The code behind.

`
using IrcDotNet;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Documents;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Navigation;
using System.Windows.Shapes;
using System.Windows.Threading;


namespace IrcDotNetBot
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        private StandardIrcClient ircClient1;

        StringBuilder sb = new StringBuilder();

        public MainWindow()
        {
            InitializeComponent();
        }

        private void ConnectButton_Click(object sender, RoutedEventArgs e)
        {
            Connect();
        }

        private void DisconnectButton_Click(object sender, RoutedEventArgs e)
        {
            if(ircClient1 != null)
            {
                ircClient1.Disconnect();
            }
        }

        private void JoinButton_Click(object sender, RoutedEventArgs e)
        {
            if (ircClient1 != null)
            {
                ircClient1.Channels.Join("#MyChannel");
            }
        }

        private void LeaveButton_Click(object sender, RoutedEventArgs e)
        {
            if (ircClient1 != null)
            {
                ircClient1.Channels.Leave("#MyChannel");
            }
        }

        private void Window_Closing(object sender, System.ComponentModel.CancelEventArgs e)
        {
            if (ircClient1 != null)
            {
                ircClient1.Disconnect();
            }
        }

        public void Connect()
        {
            IrcUserRegistrationInfo user = new IrcUserRegistrationInfo();

            user.Password = "";
            user.NickName = "Guest";
            user.UserName = "Guest";
            user.RealName = "Guest";


            // Create instances of IRC clients.
            ircClient1 = new StandardIrcClient();
#if DEBUG
            ircClient1.ClientId = "1";
#endif
            ircClient1.FloodPreventer = new IrcStandardFloodPreventer(4, 2000);
            ircClient1.Connected += ircClient1_Connected;
            ircClient1.ConnectFailed += ircClient1_ConnectFailed;
            ircClient1.Disconnected += ircClient1_Disconnected;
            ircClient1.Error += ircClient1_Error;
            ircClient1.ProtocolError += ircClient1_ProtocolError;
            ircClient1.Registered += ircClient1_Registered;
            ircClient1.MotdReceived += ircClient1_MotdReceived;
            ircClient1.NetworkInformationReceived += ircClient1_NetworkInformationReceived;
            ircClient1.ServerVersionInfoReceived += ircClient1_ServerVersionInfoReceived;
            ircClient1.ServerTimeReceived += ircClient1_ServerTimeReceived;
            ircClient1.ServerLinksListReceived += ircClient1_ServerLinksListReceived;
            ircClient1.ServerStatsReceived += ircClient1_ServerStatsReceived;
            ircClient1.WhoReplyReceived += ircClient1_WhoReplyReceived;
            ircClient1.WhoIsReplyReceived += ircClient1_WhoIsReplyReceived;
            ircClient1.WhoWasReplyReceived += ircClient1_WhoWasReplyReceived;
            ircClient1.ChannelListReceived += ircClient1_ChannelListReceived;

            ircClient1.Connect("irc.freenode.net", 6667, false, user);
        }

      #region IRC Client 1 Event Handlers

        private void ircClient1_Connected(object sender, EventArgs e)
        {
           
            sb.AppendLine("Connected");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_ConnectFailed(object sender, IrcErrorEventArgs e)
        {
            sb.AppendLine("ConnectFailed");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Disconnected(object sender, EventArgs e)
        {
            sb.AppendLine("Disconnected");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Error(object sender, IrcErrorEventArgs e)
        {
            sb.AppendLine("Error");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_ProtocolError(object sender, IrcProtocolErrorEventArgs e)
        {
            sb.AppendLine("ProtocolError");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Registered(object sender, EventArgs e)
        {
            ircClient1.LocalUser.ModesChanged += ircClient1_LocalUser_ModesChanged;
            ircClient1.LocalUser.NickNameChanged += ircClient1_LocalUser_NickNameChanged;
            ircClient1.LocalUser.IsAwayChanged += ircClient1_LocalUser_IsAwayChanged;
            ircClient1.LocalUser.JoinedChannel += ircClient1_LocalUser_JoinedChannel;
            ircClient1.LocalUser.LeftChannel += ircClient1_LocalUser_LeftChannel;
            ircClient1.LocalUser.MessageSent += ircClient1_LocalUser_MessageSent;
            ircClient1.LocalUser.NoticeSent += ircClient1_LocalUser_NoticeSent;
            ircClient1.LocalUser.MessageReceived += ircClient1_LocalUser_MessageReceived;
            ircClient1.LocalUser.NoticeReceived += ircClient1_LocalUser_NoticeReceived;
        }

        private void ircClient1_MotdReceived(object sender, EventArgs e)
        {
            sb.AppendLine("MotdReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_NetworkInformationReceived(object sender, EventArgs e)
        {
            sb.AppendLine("NetworkInformationReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_ServerVersionInfoReceived(object sender, IrcServerVersionInfoEventArgs e)
        {
            sb.AppendLine("ServerVersionInfoReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_ServerTimeReceived(object sender, IrcServerTimeEventArgs e)
        {
            sb.AppendLine("ServerTimeReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_ServerLinksListReceived(object sender, IrcServerLinksListReceivedEventArgs e)
        {
            sb.AppendLine("ServerLinksListReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_ServerStatsReceived(object sender, IrcServerStatsReceivedEventArgs e)
        {
            sb.AppendLine("ServerStatsReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_WhoReplyReceived(object sender, EventArgs e)
        {
            sb.AppendLine("WhoReplyReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_WhoIsReplyReceived(object sender, IrcUserEventArgs e)
        {
            sb.AppendLine("WhoIsReplyReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_WhoWasReplyReceived(object sender, IrcUserEventArgs e)
        {
            sb.AppendLine("WhoWasReplyReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_ChannelListReceived(object sender, IrcChannelListReceivedEventArgs e)
        {
            sb.AppendLine("ChannelListReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_LocalUser_ModesChanged(object sender, EventArgs e)
        {
            sb.AppendLine("ModesChanged");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_LocalUser_NickNameChanged(object sender, EventArgs e)
        {
            sb.AppendLine("NickNameChanged");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_LocalUser_IsAwayChanged(object sender, EventArgs e)
        {
            sb.AppendLine("IsAwayChanged");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_LocalUser_JoinedChannel(object sender, IrcChannelEventArgs e)
        {
            e.Channel.UsersListReceived += ircClient1_Channel_UsersListReceived;
            e.Channel.ModesChanged += ircClient1_Channel_ModesChanged;
            e.Channel.TopicChanged += ircClient1_Channel_TopicChanged;
            e.Channel.UserJoined += ircClient1_Channel_UserJoined;
            e.Channel.UserLeft += ircClient1_Channel_UserLeft;
            e.Channel.UserKicked += ircClient1_Channel_UserKicked;
            e.Channel.UserInvited += ircClient1_Channel_UserInvited;
            e.Channel.MessageReceived += ircClient1_Channel_MessageReceived;
            e.Channel.NoticeReceived += ircClient1_Channel_NoticeReceived;
        }

        private void ircClient1_LocalUser_LeftChannel(object sender, IrcChannelEventArgs e)
        {
            e.Channel.UsersListReceived -= ircClient1_Channel_UsersListReceived;
            e.Channel.ModesChanged -= ircClient1_Channel_ModesChanged;
            e.Channel.TopicChanged -= ircClient1_Channel_TopicChanged;
            e.Channel.UserJoined -= ircClient1_Channel_UserJoined;
            e.Channel.UserLeft -= ircClient1_Channel_UserLeft;
            e.Channel.UserKicked -= ircClient1_Channel_UserKicked;
            e.Channel.UserInvited -= ircClient1_Channel_UserInvited;
            e.Channel.MessageReceived -= ircClient1_Channel_MessageReceived;
            e.Channel.NoticeReceived -= ircClient1_Channel_NoticeReceived;
        }

        private void ircClient1_LocalUser_MessageSent(object sender, IrcMessageEventArgs e)
        {
            sb.AppendLine("MessageSent");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_LocalUser_NoticeSent(object sender, IrcMessageEventArgs e)
        {
            sb.AppendLine("NoticeSent");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_LocalUser_MessageReceived(object sender, IrcMessageEventArgs e)
        {
            sb.AppendLine("MessageReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_LocalUser_NoticeReceived(object sender, IrcMessageEventArgs e)
        {
            sb.AppendLine("NoticeReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_User_Quit(object sender, IrcCommentEventArgs e)
        {
            sb.AppendLine("Quit");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Channel_UsersListReceived(object sender, EventArgs e)
        {
            sb.AppendLine("UsersListReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Channel_ModesChanged(object sender, EventArgs e)
        {
            sb.AppendLine("ModesChanged");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Channel_TopicChanged(object sender, EventArgs e)
        {
            sb.AppendLine("TopicChanged");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Channel_UserJoined(object sender, IrcChannelUserEventArgs e)
        {
            e.ChannelUser.User.Quit += ircClient1_User_Quit;

            sb.AppendLine("UserJoined");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Channel_UserLeft(object sender, IrcChannelUserEventArgs e)
        {
            e.ChannelUser.User.Quit -= ircClient1_User_Quit;

            sb.AppendLine("UserLeft");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Channel_UserKicked(object sender, IrcChannelUserEventArgs e)
        {
            sb.AppendLine("UserKicked");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Channel_UserInvited(object sender, IrcUserEventArgs e)
        {
            sb.AppendLine("UserInvited");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Channel_MessageReceived(object sender, IrcMessageEventArgs e)
        {
            sb.AppendLine("MessageReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        private void ircClient1_Channel_NoticeReceived(object sender, IrcMessageEventArgs e)
        {
            sb.AppendLine("NoticeReceived");
            Dispatcher.Invoke(DispatcherPriority.Normal, new Action(() => tbMultiLine.Text = sb.ToString()));
        }

        #endregion
    }
}
`